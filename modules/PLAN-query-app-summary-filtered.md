# Plan: Add query_app_summary_filtered API

## Overview

Add a new API method `query_app_summary_filtered` that returns app-type counts with filters applied. This will enable the "All Services" dropdown in the job list UI to show accurate counts when filtering by status, date range, or search terms.

## Current State

### Existing `query_app_summary` (SchedulerDB.pm:519-531)

```perl
sub query_app_summary
{
    my($self, $user_id) = @_;

    my $res = $self->dbh->selectall_arrayref(qq(SELECT count(id) as count, application_id
                                                FROM Task
                                                WHERE owner = ?
                                                GROUP BY application_id), undef, $user_id);

    my $ret = {};
    $ret->{$_->[1]} = int($_->[0]) foreach @$res;
    return $ret;
}
```

**Limitations:**
- No filtering support
- Does not include ArchivedTask table
- Returns counts for ALL apps, not filtered by status/date/search

### Frontend Usage (JobContainerActionBar.js:286-319)

Currently, app counts are calculated client-side from loaded jobs:

```javascript
getFilterLabels: function (jobs) {
  var info = {};
  jobs.forEach(function (job) {
    info[job.application_name] = job.application_name in info ? info[job.application_name] + 1 : 1;
  });
  // ... builds dropdown options with counts
}
```

**Problem:** Counts reflect only the current page of jobs, not the total filtered count.

## Proposed Solution

### 1. API Specification Change (AppService.spec)

Add after line 90:

```
funcdef query_app_summary_filtered(SimpleTaskFilter simple_filter)
    returns (mapping<app_id app, int count> status);
```

### 2. Backend Implementation

#### AppServiceImpl.pm

Add new method (after `query_app_summary` around line 916):

```perl
=head2 query_app_summary_filtered

  $status = $obj->query_app_summary_filtered($simple_filter)

Return a summary of the counts of apps for the authenticated user,
filtered by the given SimpleTaskFilter. The filter's 'app' field is
ignored since we want counts for all apps.

=cut

sub query_app_summary_filtered
{
    my $self = shift;
    my($simple_filter) = @_;

    my @_bad_arguments;
    (ref($simple_filter) eq 'HASH') or push(@_bad_arguments, "Invalid type for argument \"simple_filter\" (value was \"$simple_filter\")");
    if (@_bad_arguments) {
        my $msg = "Invalid arguments passed to query_app_summary_filtered:\n" . join("", map { "\t$_\n" } @_bad_arguments);
        die $msg;
    }

    my $ctx = $Bio::KBase::AppService::Service::CallContext;
    my($status);
    #BEGIN query_app_summary_filtered

    # Build cache key from filter (excluding app since we want all apps)
    my $filter_key = join(':',
        $simple_filter->{status} // '',
        $simple_filter->{start_time} // '',
        $simple_filter->{end_time} // '',
        $simple_filter->{search} // ''
    );

    $status = $self->_redis_get_or_compute($ctx->user_id, "query_app_summary_filtered:$filter_key",
                                           sub {
                                               return $self->{scheduler_db}->query_app_summary_filtered($ctx->user_id, $simple_filter);
                                           });

    #END query_app_summary_filtered
    my @_bad_returns;
    (ref($status) eq 'HASH') or push(@_bad_returns, "Invalid type for return variable \"status\" (value was \"$status\")");
    if (@_bad_returns) {
        my $msg = "Invalid returns passed to query_app_summary_filtered:\n" . join("", map { "\t$_\n" } @_bad_returns);
        die $msg;
    }
    return($status);
}
```

#### SchedulerDB.pm

Add new method (after `query_app_summary_async` around line 553):

```perl
=item B<query_app_summary_filtered>

Return a summary of the counts of apps for the specified user,
filtered by the given SimpleTaskFilter. Includes both Task and
ArchivedTask tables for consistency.

Note: The 'app' field in the filter is ignored since we want
counts for ALL apps matching the other filter criteria.

=cut

sub query_app_summary_filtered
{
    my($self, $user_id, $simple_filter) = @_;

    require DateTime::Format::MySQL;
    require DateTime::Format::DateParse;

    #
    # Build filter conditions (excluding app filter - we want counts for all apps)
    #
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

    # NOTE: Intentionally NOT filtering by app - we want counts for all apps
    # if (my $app = $simple_filter->{app}) { ... }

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

    #
    # Query both Task and ArchivedTask tables
    #
    my $qry = qq(
        SELECT application_id, SUM(cnt) as count FROM (
            SELECT t.application_id, COUNT(t.id) as cnt
            FROM Task t JOIN TaskState ts ON t.state_code = ts.code
            WHERE $cond
            GROUP BY t.application_id
            UNION ALL
            SELECT t.application_id, COUNT(t.id) as cnt
            FROM ArchivedTask t JOIN TaskState ts ON t.state_code = ts.code
            WHERE $cond
            GROUP BY t.application_id
        ) combined
        GROUP BY application_id
    );

    my $res = $self->dbh->selectall_arrayref($qry, undef, @param, @param);

    my $ret = {};
    $ret->{$_->[0]} = int($_->[1]) foreach @$res;
    return $ret;
}
```

### 3. Frontend Integration

#### Option A: Call on Filter Change (Recommended)

Update `JobContainerActionBar.js` to fetch app counts when status filter changes:

```javascript
// In JobContainerActionBar.js

// Add method to fetch filtered app counts
fetchFilteredAppCounts: function(filter) {
  var self = this;

  // Build filter object (excluding app - we want all apps)
  var apiFilter = {};
  if (filter.status && filter.status !== 'all') {
    apiFilter.status = filter.status;
  }
  // Could add start_time, end_time, search if needed

  window.App.api.service('AppService.query_app_summary_filtered', [apiFilter])
    .then(function(appCounts) {
      // appCounts = { "GenomeAssembly2": 15, "ComprehensiveGenomeAnalysis": 8, ... }
      self.updateDropdownFromCounts(appCounts);
    });
},

updateDropdownFromCounts: function(appCounts) {
  var self = this;
  var apps = [];

  // Add 'all apps' option
  var totalCount = 0;
  for (var k in appCounts) {
    totalCount += appCounts[k];
  }
  apps.push({ label: 'All Services (' + totalCount + ')', value: 'all', selected: self.filters.app === 'all' });

  // Add each app with count
  for (var k in appCounts) {
    if (appCounts.hasOwnProperty(k)) {
      apps.push({
        label: formatter.serviceLabel(k) + ' (' + appCounts[k] + ')',
        serviceLabel: formatter.serviceLabel(k),
        value: k,
        count: appCounts[k],
        selected: k === self.filters.app
      });
    }
  }

  // Sort by service name
  apps.sort(function(a, b) { return (b.serviceLabel < a.serviceLabel) ? 1 : -1; });

  this._selector.set('options', apps);
}
```

Call `fetchFilteredAppCounts` when:
1. Page loads (with empty filter)
2. Status filter changes
3. Date range changes (if implemented)

#### Option B: Extend JobManager.getStatus()

Alternatively, extend the existing `getStatus()` polling to also fetch app counts:

```javascript
// In JobManager.js getStatus()

// Fetch both status summary and app summary in parallel
var statusPromise = window.App.api.service('AppService.query_task_summary', []);
var appPromise = window.App.api.service('AppService.query_app_summary_filtered', [currentFilter]);

Promise.all([statusPromise, appPromise]).then(function(results) {
  var statusCounts = results[0];
  var appCounts = results[1];

  Topic.publish('/JobStatus', { ...statusCounts });
  Topic.publish('/JobAppCounts', appCounts);  // New topic
});
```

Then `JobContainerActionBar` subscribes to `/JobAppCounts` topic.

## Caching Strategy

### Redis Cache

- **Key format:** `{user_id}:query_app_summary_filtered:{status}:{start_time}:{end_time}:{search}`
- **TTL:** 60 seconds (shorter than archive count cache since active tasks change)
- **Invalidation:** Cache expires naturally; could add explicit invalidation on job status change

### Why This TTL?

- Active task counts change frequently (new jobs, completions)
- 60 seconds balances freshness vs. database load
- Polling interval is 30 seconds, so counts refresh every 1-2 polls

## Database Query Optimization

### Indexes to Consider

Ensure these indexes exist for optimal query performance:

```sql
-- For Task table
CREATE INDEX idx_task_owner_app_state ON Task(owner, application_id, state_code);
CREATE INDEX idx_task_owner_submit ON Task(owner, submit_time DESC);

-- For ArchivedTask table
CREATE INDEX idx_archived_owner_app_state ON ArchivedTask(owner, application_id, state_code);
CREATE INDEX idx_archived_owner_submit ON ArchivedTask(owner, submit_time DESC);
```

### Query Execution Plan

The UNION ALL approach is efficient because:
1. Each subquery can use indexes independently
2. No deduplication needed (UNION ALL vs UNION)
3. Final GROUP BY operates on pre-aggregated data

## Testing Checklist

- [ ] API returns correct counts with no filter
- [ ] API returns correct counts filtered by status (queued, in-progress, completed, failed)
- [ ] API returns correct counts filtered by date range
- [ ] API returns correct counts with search term
- [ ] API returns correct counts with combined filters
- [ ] Archived tasks are included in counts
- [ ] Redis caching works correctly
- [ ] Frontend dropdown updates correctly on filter change
- [ ] Performance is acceptable with large job history

## Migration Notes

1. **Backward compatible:** Existing `query_app_summary` remains unchanged
2. **No database schema changes required**
3. **Frontend can be deployed independently** (falls back to current client-side counting)
4. **Redis cache key uses new prefix** so no conflicts with existing cache

## Files to Modify

| File | Changes |
|------|--------|
| `AppService.spec` | Add `query_app_summary_filtered` funcdef |
| `lib/Bio/KBase/AppService/AppServiceImpl.pm` | Add wrapper method |
| `lib/Bio/KBase/AppService/SchedulerDB.pm` | Add implementation |
| `public/js/p3/widget/JobContainerActionBar.js` | Call new API, update dropdown |
| `public/js/p3/JobManager.js` | Optionally extend polling to include app counts |

## Relationship to enumerate_tasks_filtered Plan

This plan shares the filter-building logic with the `enumerate_tasks_filtered` archive support plan. If implementing both:

1. Extract `_build_filter_conditions` as a shared helper (as proposed in that plan)
2. Reuse in both `enumerate_tasks_filtered` and `query_app_summary_filtered`
3. Consider implementing together to share testing effort
