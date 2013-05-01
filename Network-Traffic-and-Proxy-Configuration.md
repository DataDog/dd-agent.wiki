If your network configuration restricted outbound traffic, you can choose to proxy all agent traffic through one or several agents that have more permissive outbound policies.

## Network Security

1. **Traffic is always initiated by the agent to Datadog. No sessions are ever initiated from Datadog back to the agent**
2. All traffic is sent over SSL.
3. The destination for all agent data is `app.datadoghq.com`. It is a **CNAME**; its IP address is subject to change but belongs to the ranges:

>     23.20.0.0/14 (23.20.0.0 – 23.23.255.255)
>     50.16.0.0/15 (50.16.0.0 - 50.17.255.255)
>     50.18.0.0/16 (50.18.0.0 - 50.18.255.255)
>     50.19.0.0/16 (50.19.0.0 - 50.19.255.255)
>     50.112.0.0/16 (50.112.0.0 - 50.112.255.255)
>     54.224.0.0/15 (54.224.0.0 - 54.225.255.255)
>     54.226.0.0/15 (54.226.0.0 - 54.227.255.255)
>     67.202.0.0/18 (67.202.0.0 - 67.202.63.255) 
>     72.44.32.0/19 (72.44.32.0 - 72.44.63.255) 
>     75.101.128.0/17 (75.101.128.0 - 75.101.255.255) 
>     107.20.0.0/14 (107.20.0.0 - 107.23.255.255)
>     174.129.0.0/16 (174.129.0.0 - 174.129.255.255) 
>     184.72.0.0/18 (184.72.0.0 – 184.72.63.255)
>     184.72.64.0/18 (184.72.64.0 - 184.72.127.255) 
>     184.72.128.0/17 (184.72.128.0 - 184.72.255.255)
>     184.73.0.0/16 (184.73.0.0 – 184.73.255.255) 
>     184.169.128.0/17 (184.169.128.0 - 184.169.255.255)
>     204.236.192.0/18 (204.236.192.0 - 204.236.255.255) 
>     204.236.128.0/18 (204.236.128.0 - 204.236.191.255)

## Open Ports

* 17123: agent forwarder, used to buffer traffic in case of network splits between the agent and Datadog
* 17124: optional graphite adapter
* 17125: local metric frontend, a.k.a. Pup
* 8125: dogstatsd

Starting with version 3.4.0, these ports are available on localhost (127.0.0.1, ::1 and fe80::1 only), unless `non_local_traffic` is set to true.

## Default Agent Network Traffic

### RedHat and CentOS 5 (python2.4-based)

If you run CentOS 5 you can run the agent by simply installing `datadog-agent-base`. In this case traffic flows like this:

    datadog-agent --(https)--> https://app.datadoghq.com


### Debian, Ubuntu, Mac OS X (python2.6-based)

In most cases (on linux) you run the agent by installing `datadog-agent`: In that case traffic flows like this:

    datadog-agent --(localhost:17123)--> datadog-agent --(https)--> https://app.datadoghq.com

## Using datadog-agent as a Proxy

1. Designate one node **that runs datadog-agent** as the proxy. In this example assume that the proxy name is `proxy-node`. This node **must** be able to reach https://app.datadoghq.com.
2. Verify SSL connectivity on `proxy-node`

    `curl -v https://app.datadoghq.com/event/stream 2>&1 | grep "200 OK"`

3. Allow non-local traffic on `proxy-node` by changing the following line in `/etc/dd-agent/datadog.conf`. `# non_local_traffic: no` should read `non_local_traffic: yes`.

4. Make sure `proxy-node` can be reached from the other nodes over port 17123. Start the agent on the `proxy-node` and run on the other nodes:

    `curl -v http://proxy-node:17123/status 2>&1 | grep "200 OK"`

5. Update non-proxy nodes to forward to `proxy-node`. Simply change the following line in `/etc/dd-agent/datadog.conf` from:

    `dd_url: https://app.datadoghq.com`
to
    `dd_url: http://proxy-node:17123`

6. Verify on the [Infrastructure page](https://app.datadoghq.com/infrastructure#overview) that all nodes report data to Datadog.