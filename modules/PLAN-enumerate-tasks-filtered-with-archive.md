# Plan: Add Archived Tasks Support to enumerate_tasks_filtered

## Problem

Currently there's an inconsistency in how archived tasks are handled:

| Method | Includes ArchivedTask? |
|--------|----------------------|
| `enumerate_tasks` | ✅ Yes |
| `enumerate_tasks_filtered` | ❌ No (only queries `Task`) |
| `query_task_summary` | ✅ Yes (uses UNION ALL) |
| `query_app_summary` | ❌ No (only queries `Task`) |

## Proposed Solution

Update `enumerate_tasks_filtered` in `lib/Bio/KBase/AppService/SchedulerDB.pm` to include archived tasks, following the same pagination pattern as `enumerate_tasks`.

### Key Files

- `lib/Bio/KBase/AppService/SchedulerDB.pm` - Main implementation (lines 821+)
- `lib/Bio/KBase/AppService/AppServiceImpl.pm` - API wrapper (lines 1223+)
- `AppService.spec` - API specification (lines 104-112)

### Current SimpleTaskFilter Structure (from spec)

```
typedef structure {
    string start_time;
    string end_time;
    app_id app;
    string search;
    string status;
} SimpleTaskFilter;
```

## Implementation

### 1. Add Helper Method: `_build_filter_conditions`

Extract filter condition building into a reusable method:

```perl
sub _build_filter_conditions
{
    my($self, $user_id, $simple_filter) = @_;

    my @cond;
    my @param;

    push(@cond, "owner = ?");
    push(@param, $user_id);

    if (my $t = $simple_filter->{start_time})
    {
        my $dt = DateTime::Format::DateParse->parse_datetime($t);
        if ($dt)
        {
            push(@cond, "t.submit_time >= ?");
            push(@param, DateTime::Format::MySQL->format_datetime($dt));
        }
    }

    if (my $t = $simple_filter->{end_time})
    {
        my $dt = DateTime::Format::DateParse->parse_datetime($t);
        if ($dt)
        {
            push(@cond, "t.submit_time <= ?");
            push(@param, DateTime::Format::MySQL->format_datetime($dt));
        }
    }

    if (my $app = $simple_filter->{app})
    {
        if ($app =~ /^[0-9a-zA-Z]+$/)
        {
            push(@cond, "t.application_id = ?");
            push(@param, $app);
        }
    }

    if (my $st = $simple_filter->{status})
    {
        if ($st =~ /^[-0-9a-zA-Z]+$/)
        {
            push(@cond, "ts.service_status = ?");
            push(@param, $st);
        }
    }

    if (my $search_text = $simple_filter->{search})
    {
        push(@cond, "MATCH t.search_terms AGAINST (?)");
        push(@param, $search_text);
    }

    my $cond = join(" AND ", map { "($_)" } @cond);

    return ($cond, @param);
}
```

### 2. Add Cached Archive Count Method

Use Redis (already in use for `query_task_summary` and `query_app_summary`) to cache archive counts:

```perl
sub get_filtered_archive_count
{
    my($self, $user_id, $simple_filter) = @_;

    # Build a cache key
    my $filter_key = join(':',
        $simple_filter->{status} // '',
        $simple_filter->{app} // '',
        $simple_filter->{start_time} // '',
        $simple_filter->{end_time} // '',
        $simple_filter->{search} // ''
    );

    return $self->_redis_get_or_compute(
        $user_id,
        "archive_count:$filter_key",
        sub {
            my ($cond, @param) = $self->_build_filter_conditions($user_id, $simple_filter);
            my $count_qry = qq(SELECT COUNT(t.id)
                               FROM ArchivedTask t JOIN TaskState ts ON t.state_code = ts.code
                               WHERE $cond);
            my $res = $self->dbh->selectcol_arrayref($count_qry, undef, @param);
            return $res->[0] // 0;
        },
        300  # TTL: 5 minutes
    );
}
```

### 3. Updated `enumerate_tasks_filtered`

```perl
sub enumerate_tasks_filtered
{
    my($self, $user_id, $offset, $count, $simple_filter) = @_;

    require DateTime::Format::MySQL;
    require DateTime::Format::DateParse;

    #
    # Build filter conditions (shared between active and archive queries)
    #
    my ($cond, @param) = $self->_build_filter_conditions($user_id, $simple_filter);

    my $ret_fields = "t.id, t.parent_task, t.application_id, t.params, t.owner, ";
    for my $x (qw(submit_time start_time finish_time))
    {
        $ret_fields .= "IF($x = default($x), '', DATE_FORMAT(CONVERT_TZ(`$x`, \@\@session.time_zone, '+00:00'), '%Y-%m-%dT%TZ')) as $x, ";
    }
    $ret_fields .= "IF(t.finish_time != default(t.finish_time) AND t.start_time != default(t.start_time), timediff(t.finish_time, t.start_time), '') as elapsed_time, ";
    $ret_fields .= "ts.service_status";

    my $dbh = $self->dbh;

    #
    # Count filtered active tasks (always fresh - these change frequently)
    #
    my $active_count_qry = qq(SELECT COUNT(t.id)
                              FROM Task t JOIN TaskState ts ON t.state_code = ts.code
                              WHERE $cond);
    my $active_count = $dbh->selectcol_arrayref($active_count_qry, undef, @param)->[0] // 0;

    #
    # Count filtered archived tasks (cached - these rarely change)
    #
    my $archive_total = $self->get_filtered_archive_count($user_id, $simple_filter);

    my $total_tasks = $active_count + $archive_total;

    #
    # Determine which tables to query based on offset/count
    #
    my $rec_start = $offset;
    my $rec_end = $offset + $count - 1;

    my $need_active = 0;
    my $need_archive = 0;
    my $active_offset = 0;
    my $active_limit = 0;
    my $archive_offset = 0;
    my $archive_limit = 0;

    if ($offset >= $active_count)
    {
        # Entirely in archive
        $need_archive = 1;
        $archive_offset = $offset - $active_count;
        $archive_limit = $count;
    }
    elsif ($rec_end >= $active_count)
    {
        # Spans both tables
        $need_active = 1;
        $need_archive = 1;
        $active_offset = $offset;
        $active_limit = $active_count - $offset;
        $archive_offset = 0;
        $archive_limit = $count - $active_limit;
    }
    else
    {
        # Entirely in active
        $need_active = 1;
        $active_offset = $offset;
        $active_limit = $count;
    }

    my $tasks = [];

    if ($need_active)
    {
        my $active_qry = qq(SELECT $ret_fields
                            FROM Task t JOIN TaskState ts ON t.state_code = ts.code
                            WHERE $cond
                            ORDER BY t.submit_time DESC
                            LIMIT ?
                            OFFSET ?);
        my $sth = $dbh->prepare($active_qry);
        $sth->execute(@param, $active_limit, $active_offset);
        while (my $task = $sth->fetchrow_hashref())
        {
            push(@$tasks, $self->format_task_for_service($task));
        }
    }

    if ($need_archive)
    {
        my $archive_qry = qq(SELECT $ret_fields
                             FROM ArchivedTask t JOIN TaskState ts ON t.state_code = ts.code
                             WHERE $cond
                             ORDER BY t.submit_time DESC
                             LIMIT ?
                             OFFSET ?);
        my $sth = $dbh->prepare($archive_qry);
        $sth->execute(@param, $archive_limit, $archive_offset);
        while (my $task = $sth->fetchrow_hashref())
        {
            push(@$tasks, $self->format_task_for_service($task));
        }
    }

    return ($tasks, $total_tasks);
}
```

## Caching Strategy

**Why cache archived task counts:**
- Archived tasks rarely change (only when archiving runs)
- Count queries on ArchivedTask can be expensive
- 5-minute TTL is acceptable since pagination still works if slightly stale

**Why NOT cache active task counts:**
- Active tasks change frequently (new submissions, completions)
- Need accurate counts for proper pagination boundaries

**Redis cache key format:**
```
{user_id}:archive_count:{status}:{app}:{start_time}:{end_time}:{search}
```

## Future Consideration: query_app_summary_filtered

Once this is implemented, the same pattern can be used to add `query_app_summary_filtered` which would return app-type counts with filters applied. This would fix the "All Services" dropdown in the job list UI to show accurate counts when filtering by status.

### Spec addition:
```
funcdef query_app_summary_filtered(SimpleTaskFilter simple_filter)
    returns (mapping<app_id app, int count> status);
```

### Implementation would:
1. Use `_build_filter_conditions` (excluding the `app` filter)
2. Query both Task and ArchivedTask tables
3. Group by `application_id`
4. Cache via Redis with appropriate TTL
