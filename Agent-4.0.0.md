The Datadog Agent 4.0.0 is planned for release on **12-12-2013**

This version contains various bug fixes and new features that are mostly impacting the following integrations:
- [Cassandra, Tomcat, SolR, ACtiveMQ and JMX checks](https://github.com/DataDog/dd-agent/wiki/Agent-4.0.0#cassandra-tomcat-solr-activemq-and-jmx-checks)
- [HAProxy](https://github.com/DataDog/dd-agent/wiki/Agent-4.0.0#haproxy)
- [Redis](https://github.com/DataDog/dd-agent/wiki/Agent-4.0.0#redis)

If you are already using these integrations, please **read the corresponding sections** before upgrading to 4.0.0.



## Cassandra, Tomcat, SolR, ActiveMQ and JMX checks
The new version of the Agent includes a new in-house JMX Connector (JMXFetch: https://github.com/Datadog/jmxfetch) which is more efficient and more reliable than the previous connector (JMXTerm). The new connector **will be limited to 100 metrics per instance**. This limit was implemented as depending on your configuration, the check could collect tens of thousands of metrics which would cause high resources consumption (CPU/Memory/Network).
To see if you are hitting that limit, you can simply read the info page after the agent has started.

* If you are hitting the limit, you can easily customize the metrics you want to collect by following this guide:
http://docs.datadoghq.com/integrations/java/
* If you need to increase the limit of 100 metrics per instance, please get in touch with support@datadoghq.com

### If you had the Cassandra integration configured with datadog.conf
You were then using the previous version of our Cassandra check that was collecting metrics using NodeTool.
The new version is collecting metrics directly from the JMX MBeanserver. Your configuration of the check will automatically be migrated to a checks.d, which means it will create a cassandra.yaml file in your conf.d directory.
Using directly JMX will make the check more reliable and more efficient.
It will also give you more detailed metrics (on a per Column Family/Keyspace basis).
However most of your metrics **will have a different name.**
It means that if you had any existing custom dashboards or alerts **you will have to update them**.

### If you had the Cassandra integration configured using conf.d cassandra.yaml
You are already collecting metrics directly from JMX. You won't need to update any dashboard or alerts.

## HAProxy
 - The previous version of the integration, bundled with dd-agent 3.x creates artificial hosts for each backend present in the HAProxy instance. A number of fellow customers have reported that this is confusing and we've updated the integration in the next major release of the agent (the technical details are here: https://github.com/DataDog/dd-agent/issues/617 ). The new version of the integration won't report the backend metrics as coming from these artificial hosts. There will have another tag to identify them (as explained in the github issue). It means that **you will have to update any custom dashboard and metric alerts** that you may have created to use the new tags.

- By default, the new version of the agent will only collect metrics from the "aggregate" lines of HAProxy as those are the most useful. If you want to keep collecting metrics from every backend, you need to add the following flag in your haproxy.yaml file:
```
collect_aggregates_only: False```
(See https://github.com/DataDog/dd-agent/blob/master/conf.d/haproxy.yaml.example#L8)

## Redis
In the previous version of the Agent, the metric ```redis.net.commands```  was wrongly computed.
The new version fixes that which means **that you might see a significant change of its value** when you'll upgrade to the new version of the Agent.