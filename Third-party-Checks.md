# Purpose
Suppose that you have a number of checks deployed on your hosts; checks that when executed, give you a status and a few metrics. These checks come from an existing monitoring tool (e.g. Nagios). How do you turn these checks into Datadog checks?

We have added to our agent, the ability to turn arbitrary executable checks into Datadog events and metrics. Think of it as a pretty generic integration that lets you build on what you already have deployed.

This document will walk you through the design of this generic integration. Contrary to most application-specific integration, there is no emphasis on specific metrics and it does not require custom code, simply adherence to a common protocol to communicate between the check and the agent.

In this document we use Nagios checks as an example and a reference implementation.

# Architecture
At the core, the agent assumes 3 functions:

1. Scheduling: checks are scheduled for execution on a periodic basis, with special provisions for slow and overdue checks.
2. Runtime: checks are executed in a environment, their exceptions and signals trapped properly to never cause the agent to terminate because of a bad check. Checks are expected to return a status (ok, warning, fail, unknown).
3. Notification:  Based on the status returned by each check, the agent will create a Datadog event with the appropriate content. Usually this is done when the status changes but any provision to not notify on transient errors or on flapping states.

## Relationship to the other agent processes
To provide more isolation and still take advantage of shared code, the collector forks into a separate process at start time. This new process is called the Scheduler. When the collector exits it sends a signal to the Scheduler to initiate termination.

The Scheduler shares the same configuration as the collector but only communicates events and metrics to `dogstatsd`. `dogstatsd` will in turn relay these events and metrics to Datadog on a distinct schedule.

By cleanly separating the Scheduler from the rest and only using UDP to localhost as coupling we can minimize the impact of checks misbehaving on the basic metrics collection that the rest of the agent is responsible for.

Of course the Scheduler uses the same logging infrastructure as the rest of the agent, i.e. it uses `/var/log/datadog/scheduler.log` by default and can forward messages to `syslog` if desired.

## Scheduling
Each check is scheduled to start run:

* every 60 seconds (N1) with a TTL of 10 seconds (N2)
* at least 45 seconds after the end of the previous run (N3)
* for no longer than 3 seconds at a time (N4)

N1 and N2 are designed to have periodical events scheduled for execution. In case the machine is busy doing actual work, missed checks won't execute until there are enough cycles to get them started.

N3 and N4 are here as safety valves to prevent the scheduler from spinning.

All values can be configured via `scheduler.conf`.

The scheduler itself wakes up every few seconds or so to update the schedule.

## Runtime
Each check is expected to be self-contained, i.e. checks should not have external dependencies that they cannot resolve themselves. The environment is set up anew and torn down after execution.

1. **No arguments** are passed from the Scheduler to the check.
2. **No environment variables** are set prior to execution.
3. Signals sent by the check are **trapped** by the Scheduler.

Files, locks, etc. created by the check should be managed by the check itself. The Scheduler does not track any resource used by the check (files, network connections, etc.)

Once the check is forked to execute, it will do so with a timer set to terminate the check if more than N seconds have elapsed (wall-clock time).

## Notifications
The 2 basic questions that this part answers are:

1. Whether to notify
2. Who to notify (and what to say)

Notifications are created as Datadog events.

### Whether to notify
The decision to notify or not is based on the past check history. To mimic Nagios behavior, up to the last 4 results are maintained (ok -> fail -> fail -> fail -> notify). This logic should be nicely self-contained and only rely on access to the check history.

### Who to notify
For the initial implementation, the mapping between a check and a recipient is initially statically defined in the configuration of the scheduler.

### How notifications are sent
Since notifications are Datadog events and to have as little coupling as possible between the Scheduler and the rest of the agent, events are sent to `dogstatsd`.

```yaml
notifications
  # default notification route
  - default: @me @you
  # per-check notifications if needed
  - checks:
    - check_name: @me @you this is bad
    - check_name: @someoneelse fix this
    - check_path: @pagerduty check by path
```

To effect any change, simply restart the collector.

In future versions, this mapping will be dynamically controlled from our servers so that notification routes can be updated without changing the configuration.

## Configuration
Here is an example of `scheduler.conf`

```yaml
core:
  - schedule:
    - period: 60s
    - ttl: 10s
    - quiet: 45s
    - timeout: 3s

checks:
  - locations:
    - /opt/datadog/checks:
      - glob: *
    - /usr/share/nagios/plugins/:
      - glob: check*mysql

notifications:
  # default notification route
  - default: @me @you
  # per-check notifications if needed
  - checks:
    - check_name: @me @you this is bad
    - check_name: @someoneelse fix this
    - check_path: @yetanotherperson check by path
```

# Nagios Checks

Nagios checks return results like this:

```
OK - load average: 0.44, 0.17, 0.13|load1=0.440;2.000;3.000;0; load5=0.170;2.000;3.000;0; load15=0.130;2.000;3.000;0; 
```

```
WARNING - load average: 0.85, 0.27, 0.16|load1=0.850;0.100;1.000;0; load5=0.270;0.100;1.000;0; load15=0.160;0.100;1.000;0; 
```

The Scheduler destructures these results into 2 distinct parts:

1. the event part (before the |)
2. the metrics part (after the |)

The event part is turned into a check result, complete with status and message. Notifications will be based on events.

The metrics part is turned into individual metrics, prefixed with `nagios`.

In the examples above we would have:

1. event: status=ok, message='load average: 0.44, 0.17, 0.13'
2. metrics: nagios.load1=0.44, nagios.load5=0.17, nagios.load15=0.13