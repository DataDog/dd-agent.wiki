Datadog can now ingest [Graphite](http://graphite.wikidot.com) data in real-time. `dd-agent` understands the graphite protocol  and can be configured to accept connections from [carbon-relay](http://readthedocs.org/docs/graphite/en/latest/carbon-daemons.html#carbon-relay-py).

# Step-by-step

1. Install `dd-agent` version 2.2.1 or later. Detailed instructions are available [here](http://help.datadoghq.com/kb/agent/datadog-repositories).
2. Update `/etc/dd-agent/datadog.conf` and enable the graphite listener

    [Main]
    # ...
    # ...
    # Start a graphite listener on this port
    graphite_listen_port: 17124
    # ...

http://graphite.readthedocs.org/en/latest/config-carbon.html#relay-rules-conf