Datadog can now ingest [Graphite](http://graphite.wikidot.com) data in real-time. `dd-agent` understands the graphite protocol  and can be configured to accept connections from [carbon-relay](http://readthedocs.org/docs/graphite/en/latest/carbon-daemons.html#carbon-relay-py).

# Step-by-step

1. Install `dd-agent` version 2.2.1 or later. Detailed instructions are available [here](http://help.datadoghq.com/kb/agent/datadog-repositories).
2. Update `/etc/dd-agent/datadog.conf` and enable the graphite listener
```
[Main]
# ...
# ...
# Start a graphite listener on this port
graphite_listen_port: 17124
# ...
```
3. Restart `dd-agent`
4. Update `relay-rules.conf` to send part or all your metrics to `dd-agent`.
```
# You must have exactly one section with 'default = true'
[default]
default = true
destinations = 127.0.0.1:17124:a
```
If you already use `carbon-relay`, refer to the [documentation](http://graphite.readthedocs.org/en/latest/config-carbon.html#relay-rules-conf) for more details.
5. Restart `carbon-relay`

# Using graphite data in Datadog
## Out of the Box
All graphite metrics will be transposed as-is into Datadog. Because graphite does not provide any metadata regarding the scope of the metric (e.g. where the data were captured), `dd-agent` will attach all the metrics to the host where it runs.

In other words if graphite captures a metric called `my.graphite.metric.ABC.count` and `dd-agent` runs on host `GHI`, you can get that metric on a Datadog graph defined by:

```
{
  "requests": [
    {
      "q": "my.graphite.metric.ABC.count{host:GHI}"
    }
  ],
  "events": [
    {
      "q": "events{host:GHI}"
    }
  ]
}
```