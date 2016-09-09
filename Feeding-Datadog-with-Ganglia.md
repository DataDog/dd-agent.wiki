***The ganglia integration has been deprecated in Q1 2016***

# Quickstart

The agent is able to consume [ganglia](http://ganglia.sourceforge.net) directly with very little configuration.

1. Install the agent on the `gmetad` nodes.
1. Enable ganglia in `/etc/dd-agent/datadog.conf`

```
ganglia_host: localhost
ganglia_port: 8651
```

All the ganglia metrics should appear in Datadog within a few minutes, prefixed with `ganglia.`.

# Technical Details

The agent's [checks/ganglia.py](https://github.com/DataDog/dd-agent/blob/master/checks/ganglia.py) simply connects to ganglia's `gmetad`, and connects to `ganglia_port` (usually 8651) to convert ganglia metrics into Datadog metrics.