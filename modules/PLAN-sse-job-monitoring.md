# SSE-Based Per-User Job Monitoring Plan

## Overview

Add Server-Sent Events (SSE) support to the BV-BRC AppService to provide real-time job status notifications. Users open a single SSE connection that monitors **all their jobs** across all sessions, receiving updates when jobs are created or change state from any client (browser, CLI, API).

## Why SSE Over WebSocket

| Aspect | SSE | WebSocket |
|--------|-----|-----------|
| **Direction** | Server → Client only | Bidirectional |
| **Reconnection** | Built-in auto-reconnect | Manual implementation |
| **Load balancers** | Standard HTTP routing | Requires sticky sessions or WS-aware LB |
| **Firewall/proxy** | Passes through easily | Sometimes blocked |
| **CLI support** | curl works natively | Needs library |
| **Complexity** | Lower | Higher |

SSE is the better fit because:
- Primary use case is one-way (server pushes state changes)
- Simpler infrastructure (no load balancer changes)
- Built-in reconnection (critical for long-running bioinformatics jobs)
- CLI-friendly (`curl` can consume SSE streams directly)
- Simpler to add to existing PSGI/Plack stack

## Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Browser Tab 1  │     │  Browser Tab 2  │     │   CLI Session   │
│  (monitoring)   │     │  (submits job)  │     │  (submits job)  │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         │ SSE                   │ POST                  │ POST
         │ /events/user          │ /start_app            │ start_app
         ▼                       ▼                       ▼
┌──────────────────────────────────────────────────────────────────┐
│                        AppService                                 │
│  ┌─────────────────┐    ┌─────────────────┐                      │
│  │  SSE Endpoint   │◀───│  start_app()    │──publish──┐          │
│  │  (per-user)     │    │  kill_task()    │           │          │
│  └────────┬────────┘    └─────────────────┘           │          │
│           │                                           ▼          │
│           │ subscribe                          ┌─────────────┐   │
│           └───────────────────────────────────▶│    Redis    │   │
│                                                │   Pub/Sub   │   │
└────────────────────────────────────────────────┴─────────────┴───┘
                                                        ▲
┌───────────────────────────────────────────────────────┴──────────┐
│                        Scheduler                                  │
│  ┌─────────────────┐    ┌─────────────────┐                      │
│  │  SlurmCluster   │───▶│  State Change   │──publish─────────────┘
│  │  queue_check()  │    │  Publisher      │
│  └─────────────────┘    └─────────────────┘
└──────────────────────────────────────────────────────────────────┘
```

## Event Types

### snapshot (sent on connect)
```json
{
  "event": "snapshot",
  "jobs": [
    { "task_id": "...", "app_id": "...", "state": "queued", "submit_time": "..." },
    { "task_id": "...", "app_id": "...", "state": "running", "start_time": "..." }
  ]
}
```

### job_created
```json
{
  "event": "job_created",
  "task_id": "a1b2c3d4-...",
  "app_id": "GenomeAnnotation",
  "params": { "genome_name": "MyGenome" },
  "submit_time": "2026-02-12T14:30:00Z"
}
```

### state_change
```json
{
  "event": "state_change",
  "task_id": "a1b2c3d4-...",
  "app_id": "GenomeAnnotation",
  "old_state": "queued",
  "new_state": "running",
  "timestamp": "2026-02-12T14:32:15Z"
}
```

## Redis Channel Design

Use per-user channels for efficient routing:

```
Channel: user_events:{user_id}

# Published on job submission
PUBLISH user_events:user@example.com '{"event":"job_created",...}'

# Published on state change
PUBLISH user_events:user@example.com '{"event":"state_change",...}'
```

Each SSE connection only subscribes to its user's channel, avoiding global stream filtering.

## Database Schema

### Event Logging Table (for reconnection replay)

```sql
CREATE TABLE TaskEventLog (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    task_id VARCHAR(255) NOT NULL,
    event_type VARCHAR(32) NOT NULL,
    event_data JSON NOT NULL,
    created_at DATETIME(3) DEFAULT CURRENT_TIMESTAMP(3),

    INDEX idx_user_since (user_id, id),
    INDEX idx_cleanup (created_at)
) ENGINE=InnoDB;

-- Cleanup old events (run periodically)
-- DELETE FROM TaskEventLog WHERE created_at < DATE_SUB(NOW(), INTERVAL 7 DAY);
```

## Implementation

### 1. Event Publishing - Job Creation (`AppServiceImpl.pm`)

```perl
sub start_app {
    my ($self, $app_id, $params, $workspace) = @_;

    # ... existing job creation logic ...
    my $task = $self->_create_task(...);

    # Publish to user's event channel
    $self->_publish_user_event($task->owner, {
        event       => 'job_created',
        task_id     => $task->id,
        app_id      => $task->application_id,
        submit_time => $task->submit_time,
        params      => $task->params,
    });

    return $task;
}

sub _publish_user_event {
    my ($self, $user_id, $event) = @_;

    $event->{timestamp} //= time();
    $event->{id} = $self->_next_event_id();  # For Last-Event-ID support

    my $channel = "user_events:$user_id";
    $self->{redis}->publish($channel, encode_json($event));
}
```

### 2. Event Publishing - State Changes (`SlurmCluster.pm`)

```perl
sub _update_task_state {
    my ($self, $task, $new_state_code) = @_;

    my $old_state = $task->state_code;
    return if $old_state eq $new_state_code;  # No change

    # Update database
    $task->update({
        state_code  => $new_state_code,
        finish_time => ($new_state_code =~ /[CFT]/) ? \'NOW()' : undef,
    });

    # Publish event to user's channel
    $self->_publish_user_event($task->owner, {
        event       => 'state_change',
        task_id     => $task->id,
        app_id      => $task->application_id,
        old_state   => $self->_state_code_to_name($old_state),
        new_state   => $self->_state_code_to_name($new_state_code),
        start_time  => $task->start_time,
        finish_time => $task->finish_time,
    });
}

sub _state_code_to_name {
    my ($self, $code) = @_;
    return {
        Q => 'queued',
        S => 'running',
        C => 'completed',
        F => 'failed',
        T => 'terminated',
        D => 'deleted',
    }->{$code} // $code;
}
```

### 3. SSE Endpoint (`AppServiceImpl.pm`)

```perl
sub _setup_routes {
    my ($self) = @_;

    # ... existing routes ...

    # Per-user SSE event stream
    $self->router->add_route(
        GET => '/events/user',
        sub { $self->_user_events_stream(@_) }
    );
}

sub _user_events_stream {
    my ($self, $env) = @_;

    # Authenticate
    my $session = $self->_authenticate($env);
    return [401, [], ['Authentication required']] unless $session;

    my $user_id = $session->user_id;
    my $last_event_id = $env->{HTTP_LAST_EVENT_ID};

    # Return streaming response
    return sub {
        my $responder = shift;

        my $writer = $responder->([
            200,
            [
                'Content-Type'      => 'text/event-stream',
                'Cache-Control'     => 'no-cache',
                'Connection'        => 'keep-alive',
                'X-Accel-Buffering' => 'no',
            ]
        ]);

        if ($last_event_id) {
            # Replay events since last_event_id (reconnection)
            $self->_replay_missed_events($writer, $user_id, $last_event_id);
        } else {
            # Fresh connection - send snapshot
            $self->_send_job_snapshot($writer, $user_id);
        }

        # Subscribe to user's event channel
        my $redis = EV::Hiredis->new(host => $self->{redis_host});
        my $channel = "user_events:$user_id";

        $redis->subscribe($channel, sub {
            my ($message) = @_;
            my $event = decode_json($message);
            $self->_write_sse_event($writer, $event);
        });

        # Heartbeat timer
        my $heartbeat = AnyEvent->timer(
            after    => 30,
            interval => 30,
            cb       => sub {
                eval { $writer->write(": heartbeat\n\n") };
            }
        );

        # Handle client disconnect
        if (my $io = $env->{'psgix.io'}) {
            my $on_close = sub {
                $redis->unsubscribe($channel);
                undef $heartbeat;
                eval { $writer->close };
            };

            if ($io->can('on_close')) {
                $io->on_close($on_close);
            } else {
                $self->{connections}{$user_id} = {
                    writer    => $writer,
                    cleanup   => $on_close,
                    redis     => $redis,
                    heartbeat => $heartbeat,
                };
            }
        }
    };
}

sub _send_job_snapshot {
    my ($self, $writer, $user_id) = @_;

    # Query active jobs for this user
    my @active_jobs = $self->{db}->resultset('Task')->search({
        owner      => $user_id,
        state_code => { -in => ['Q', 'S'] },  # queued or running
    }, {
        order_by => { -desc => 'submit_time' },
        rows     => 100,
    });

    my @job_summaries = map {{
        task_id     => $_->id,
        app_id      => $_->application_id,
        state       => $self->_state_code_to_name($_->state_code),
        submit_time => $_->submit_time,
        start_time  => $_->start_time,
    }} @active_jobs;

    $self->_write_sse_event($writer, {
        event => 'snapshot',
        jobs  => \@job_summaries,
    });
}

sub _replay_missed_events {
    my ($self, $writer, $user_id, $since_id) = @_;

    my @events = $self->{db}->resultset('TaskEventLog')->search({
        user_id => $user_id,
        id      => { '>' => $since_id },
    }, {
        order_by => 'id',
        rows     => 1000,
    });

    for my $event (@events) {
        $self->_write_sse_event($writer, {
            id    => $event->id,
            event => $event->event_type,
            %{ decode_json($event->event_data) },
        });
    }
}

sub _write_sse_event {
    my ($self, $writer, $event) = @_;

    my $event_type = delete $event->{event} // 'message';
    my $event_id   = delete $event->{id};

    my $output = "";
    $output .= "id: $event_id\n" if $event_id;
    $output .= "event: $event_type\n";
    $output .= "data: " . encode_json($event) . "\n";
    $output .= "\n";

    eval { $writer->write($output) };
}
```

## Client Examples

### JavaScript (Browser)

```javascript
class BVBRCJobMonitor extends EventTarget {
    constructor(authToken) {
        super();
        this.token = authToken;
        this.jobs = new Map();
        this.connect();
    }

    connect() {
        this.eventSource = new EventSource(
            `/services/app_service/events/user`,
            { headers: { 'Authorization': this.token } }
        );

        this.eventSource.addEventListener('snapshot', (e) => {
            const data = JSON.parse(e.data);
            this.jobs.clear();
            data.jobs.forEach(job => this.jobs.set(job.task_id, job));
            this.dispatchEvent(new CustomEvent('jobs_loaded', { detail: data.jobs }));
        });

        this.eventSource.addEventListener('job_created', (e) => {
            const job = JSON.parse(e.data);
            this.jobs.set(job.task_id, { ...job, state: 'queued' });
            this.dispatchEvent(new CustomEvent('job_created', { detail: job }));
        });

        this.eventSource.addEventListener('state_change', (e) => {
            const data = JSON.parse(e.data);
            const job = this.jobs.get(data.task_id);
            if (job) {
                job.state = data.new_state;
                job.start_time = data.start_time;
                job.finish_time = data.finish_time;
            }
            this.dispatchEvent(new CustomEvent('state_change', { detail: data }));

            if (['completed', 'failed', 'terminated'].includes(data.new_state)) {
                setTimeout(() => this.jobs.delete(data.task_id), 60000);
            }
        });

        this.eventSource.onerror = () => {
            console.log('SSE connection lost, reconnecting...');
        };
    }

    getActiveJobs() {
        return Array.from(this.jobs.values());
    }

    close() {
        this.eventSource?.close();
    }
}

// Usage
const monitor = new BVBRCJobMonitor(authToken);

monitor.addEventListener('jobs_loaded', (e) => {
    console.log('Active jobs:', e.detail);
    renderJobList(e.detail);
});

monitor.addEventListener('job_created', (e) => {
    showNotification(`Job ${e.detail.app_id} submitted`);
    addJobToList(e.detail);
});

monitor.addEventListener('state_change', (e) => {
    const { task_id, new_state, app_id } = e.detail;
    updateJobInList(e.detail);

    if (new_state === 'completed') {
        showNotification(`${app_id} job completed!`);
    } else if (new_state === 'failed') {
        showNotification(`${app_id} job failed`, 'error');
    }
});
```

### CLI (curl)

```bash
# Monitor all your jobs
curl -N -H "Authorization: $P3_TOKEN" \
    "https://p3.theseed.org/services/app_service/events/user"

# Output:
# event: snapshot
# data: {"jobs":[{"task_id":"abc123","app_id":"GenomeAnnotation","state":"running"}]}
#
# event: job_created
# data: {"task_id":"def456","app_id":"GenomeAssembly","submit_time":"2026-02-12T15:00:00Z"}
#
# event: state_change
# data: {"task_id":"abc123","old_state":"running","new_state":"completed"}
```

### Python

```python
import sseclient
import requests
import json

def monitor_jobs(token):
    headers = {'Authorization': token, 'Accept': 'text/event-stream'}
    response = requests.get(
        'https://p3.theseed.org/services/app_service/events/user',
        headers=headers,
        stream=True
    )

    client = sseclient.SSEClient(response)

    for event in client.events():
        data = json.loads(event.data)

        if event.event == 'snapshot':
            print(f"Active jobs: {len(data['jobs'])}")
            for job in data['jobs']:
                print(f"  {job['task_id']}: {job['app_id']} ({job['state']})")

        elif event.event == 'job_created':
            print(f"New job: {data['task_id']} ({data['app_id']})")

        elif event.event == 'state_change':
            print(f"Job {data['task_id']}: {data['old_state']} -> {data['new_state']}")

monitor_jobs(os.environ['P3_TOKEN'])
```

## Implementation Phases

### Phase 1 - Internal Events (low risk)
- Add `user_events:{user_id}` Redis channel publishing in `SlurmCluster.pm`
- Add publishing in `start_app()` for job creation
- Test with Redis CLI subscriber: `redis-cli SUBSCRIBE "user_events:testuser"`

### Phase 2 - Database Schema
- Add `TaskEventLog` table for replay support
- Log events as they're published

### Phase 3 - SSE Endpoint
- Add `/events/user` PSGI streaming endpoint to `AppServiceImpl.pm`
- Implement authentication and snapshot
- Subscribe to user's Redis channel
- Add heartbeat and cleanup

### Phase 4 - Reconnection Support
- Implement `Last-Event-ID` header handling
- Replay missed events from `TaskEventLog`

### Phase 5 - Client Libraries
- JavaScript SDK for browser integration
- Python example using `sseclient`
- CLI documentation

## Files to Modify

| Component | File | Changes |
|-----------|------|---------|
| SSE endpoint | `app_service/lib/Bio/KBase/AppService/AppServiceImpl.pm` | Add `/events/user` route |
| Job creation events | `app_service/lib/Bio/KBase/AppService/AppServiceImpl.pm` | Publish in `start_app()` |
| State change events | `app_service/lib/Bio/KBase/AppService/SlurmCluster.pm` | Publish on state transitions |
| Event replay | `app_service/lib/Bio/KBase/AppService/Schema.sql` | Add `TaskEventLog` table |
| Redis helper | `app_service/lib/Bio/KBase/AppService/AppServiceImpl.pm` | `_publish_user_event()` |

## Security Considerations

- **Authentication required** - SSE endpoint requires valid auth token
- **Per-user channels** - Users only receive events for their own jobs
- **Heartbeat** - 30-second keepalive detects stale connections
- **Event expiry** - TaskEventLog cleaned up after 7 days
