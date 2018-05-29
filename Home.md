Welcome to the wiki of the [Datadog](http://www.datadoghq.com) Agent v5.

**Although still supported, no major feature is planned for the v5 release line and we encourage users and contributors to refer to the new Agent codebase and docs, available in the [datadog-agent](https://github.com/DataDog/datadog-agent/tree/master/docs) repository.**

<p align="center"><a href="http://www.datadoghq.com"><img src="https://datadog-live.imgix.net/img/dd-dog.png" alt="Datadog Logo"></a></p>

**Check out the sidebar to start with.**

## Feeding Datadog with...
All stable integrations are documented in [Datadog](https://app.datadoghq.com/account/settings#integrations)

## Extending Datadog

First off, read about the [agent architecture](wiki/Agent-Architecture).

We are working on letting you easily extend the Datadog Agent. Right now you can:

* Write your own custom plugins called [Agent Checks](http://docs.datadoghq.com/guides/agent_checks/).
* Parse log files to extract and submit your own [metrics and events](http://docs.datadoghq.com/guides/logs/) to Datadog.