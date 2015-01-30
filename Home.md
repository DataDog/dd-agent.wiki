Welcome to the wiki of the [Datadog](http://www.datadoghq.com) Agent.

<p align="center"><a href="http://www.datadoghq.com><img src="https://www.datadoghq.com/wp-content/themes/datadog-v2.3/images/logo/datadog_logo_vertical_title_large.png" alt="Datadog Logo" width="300px"></a></p>

## Installing & Configuring

* Simple instructions available directly in [Datadog](https://app.datadoghq.com/account/settings#agent).
* Want to know what kind of traffic to expect from the Agent? Want to proxy all agent traffic through one agent? [Network Traffic and Proxy Configuration](wiki/Network-Traffic-and-Proxy-Configuration) is for you.

## Feeding Datadog with...
All stable integrations are documented in [Datadog](https://app.datadoghq.com/account/settings#integrations). If you like to feed the Datadog with exotic feeds, here's the list:

* [Feeding Datadog with Ganglia](wiki/Feeding-Datadog-with-Ganglia)
* [Feeding Datadog with Graphite](wiki/Feeding-Datadog-with-Graphite) (*experimental*)

## Extending Datadog

First off, read about the [agent architecture](wiki/Agent-Architecture).

We are working on letting you easily extend the Datadog Agent. Right now you can:

* Write your own custom plugins called [Agent Checks](http://docs.datadoghq.com/guides/agent_checks/).
* Parse log files to extract and submit your own [metrics and events](http://docs.datadoghq.com/guides/logs/) to Datadog.

## Troubleshooting/FAQ

* See [FAQ](wiki/FAQ)

## OS-specific Notes

* [SmartOS](wiki/SmartOS)