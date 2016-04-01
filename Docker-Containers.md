# Introduction

If you are using Docker on one of your hosts, you will be interested in the [Docker Integration](https://app.datadoghq.com/account/settings#integrations/docker). But you may also want to install the Agent or DogStatsD inside a Docker container. 

We provide [an image](https://github.com/DataDog/docker-dd-agent) to do so. It can also be used to run DogstatsD only following [these instructions](https://github.com/DataDog/docker-dd-agent#standalone-dogstatsd).

## Documentation

* [Agent container](https://github.com/DataDog/docker-dd-agent)
* [Description of the various Docker options that can be used to customize the metric collection](https://github.com/DataDog/docker-dd-agent/wiki/Docker-run-options)