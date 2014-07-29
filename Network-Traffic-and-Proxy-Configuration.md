## Network Security

1. **Traffic is always initiated by the agent to Datadog. No sessions are ever initiated from Datadog back to the agent**
2. All traffic is sent over SSL.
3. The destination for all agent data is `app.datadoghq.com`. It is a **CNAME**; its IP address is subject to change but belongs to the ranges:

``` 
23.20.0.0/14 (23.20.0.0 - 23.23.255.255)
50.16.0.0/15 (50.16.0.0 - 50.17.255.255)
50.19.0.0/16 (50.19.0.0 - 50.19.255.255)
54.160.0.0/13 (54.160.0.0 - 54.167.255.255)
54.196.0.0/15 (54.196.0.0 - 54.197.255.255)
54.198.0.0/16 (54.198.0.0 - 54.198.255.255)
54.204.0.0/15 (54.204.0.0 - 54.205.255.255)
54.208.0.0/15 (54.208.0.0 - 54.209.255.255)
54.210.0.0/15 (54.210.0.0 - 54.211.255.255)
54.221.0.0/16 (54.221.0.0 - 54.221.255.255)
54.224.0.0/15 (54.224.0.0 - 54.225.255.255)
54.226.0.0/15 (54.226.0.0 - 54.227.255.255)
54.234.0.0/15 (54.234.0.0 - 54.235.255.255)
54.236.0.0/15 (54.236.0.0 - 54.237.255.255)
54.242.0.0/15 (54.242.0.0 - 54.243.255.255)
54.80.0.0/13 (54.80.0.0 - 54.87.255.255)
54.88.0.0/14 (54.88.0.0 - 54.91.255.255)
54.92.0.0/16 (54.92.0.0 - 54.92.255.255)
54.92.128.0/17 (54.92.128.0 - 54.92.255.255)
67.202.0.0/18 (67.202.0.0 - 67.202.63.255)
72.44.32.0/19 (72.44.32.0 - 72.44.63.255)
75.101.128.0/17 (75.101.128.0 - 75.101.255.255)
107.20.0.0/14 (107.20.0.0 - 107.23.255.255)
174.129.0.0/16 (174.129.0.0 - 174.129.255.255)
184.72.128.0/17 (184.72.128.0 - 184.72.255.255)
184.72.64.0/18 (184.72.64.0 - 184.72.127.255)
184.73.0.0/16 (184.73.0.0 - 184.73.255.255)
204.236.192.0/18 (204.236.192.0 - 204.236.255.255)
```

## Open Ports

* 17123: agent forwarder, used to buffer traffic in case of network
  splits between the agent and Datadog
* 17124: optional graphite adapter
* 17125: local metric frontend, a.k.a. Pup
* 8125: dogstatsd

Starting with version 3.4.0, these ports are available on localhost
(127.0.0.1, ::1 and fe80::1 only), unless `non_local_traffic` is set
to true.

## Default Agent Network Traffic

### RedHat and CentOS 5 (python2.4-based)

If you run CentOS 5 you can run the agent by simply installing `datadog-agent-base`. In this case traffic flows like this:

    datadog-agent --(https)--> https://app.datadoghq.com

### Debian, Ubuntu, Mac OS X (python2.6-based)

In most cases (on linux) you run the agent by installing `datadog-agent`: In that case traffic flows like this:

    datadog-agent --(localhost:17123)--> datadog-agent --(https)--> https://app.datadoghq.com

## Using Proxies

For a detailed configuration guide on proxy setup, head over to [Proxy Configuration](Proxy-Configuration).
