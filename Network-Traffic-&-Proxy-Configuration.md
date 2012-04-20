If your network configuration restricted outbound traffic, you can choose to proxy all agent traffic through one or several agents that have more permissive outbound policies.

## Network Security

1. **Traffic is always initiated by the agent to Datadog. No sessions are ever initiated from Datadog back to the agent**
2. The destination for all agent data is `app.datadoghq.com`. It is a **CNAME**; its IP address is subject to change.
3. All traffic is sent over SSL.

## Default Agent Network Traffic

### RedHat and CentOS 5 (python2.4-based)

If you run CentOS 5 you can run the agent by simply installing `datadog-agent-base`. In this case traffic flows like this:

    datadog-agent-base --(https)--> https://app.datadoghq.com


### Debian, Ubuntu, Mac OS X (python2.6-based)

In most cases (on linux) you run the agent by installing `datadog-agent`: In that case traffic flows like this:

    datadog-agent-base --(localhost:17123)--> datadog-agent --(https)--> https://app.datadoghq.com

## Using datadog-agent` as a Proxy

1. Designate one node **that runs datadog-agent** as the proxy. In this example assume that the proxy name is `proxy-node`. This node **must** be able to reach https://app.datadoghq.com.
2. Verify SSL connectivity on `proxy-node`

    `curl -v https://app.datadoghq.com/event/stream 2>&1 | grep "200 OK"`

3. Make sure `proxy-node` can be reached from the other nodes over port 17123. Start the agent on the `proxy-node` and run on the other nodes:

    `curl -v http://proxy-node:17123/status 2>&1 | grep "200 OK"`

4. Update non-proxy nodes to forward to `proxy-node`. Simply change the following line in `/etc/dd-agent/datadog.conf` from:

    `dd_url: https://app.datadoghq.com`
to
    `dd_url: http://proxy-node:17123`

5. Verify on the [Infrastructure page](https://app.datadoghq.com/infrastructure#overview) that all nodes report data to Datadog.