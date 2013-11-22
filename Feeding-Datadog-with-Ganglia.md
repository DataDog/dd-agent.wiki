# Quickstart

The agent is able to consume [ganglia](http://ganglia.sourceforge.net) directly with very little configuration.

1. Install the agent on the `gmetad` nodes.
1. Enable ganglia in `/etc/dd-agent/datadog.conf`

```
ganglia_host: localhost
ganglia_port: 8651
```

All the ganglia metrics should appear in Datadog within a few minutes, prefixed with `ganglia.`.