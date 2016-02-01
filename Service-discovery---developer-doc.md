# Extending service discovery

## Overview

Service discovery is based on two main components:
- **the discovery backend**: responsible for finding new services to monitor, and detecting that a previously running service has stopped. Each one of these situations then triggers a configuration reload for the checks in the Datadog agent.
- **the configuration store**: takes care of retrieving the configuration templates in the store used for this purpose (etcd, consul...). The mother class is also responsible for falling back to an auto configuration if possible.

User documentation for service discovery can be found [here](https://github.com/DataDog/dd-agent/wiki/Service-discovery).

## Adding a new discovery backend

As of today service discovery is only done through Docker.

(TODO)

## Supporting a new configuration store

The agent can work with etcd and consul right now.

(TODO)

## Bonus

Integrate with platforms to add tags, etc...