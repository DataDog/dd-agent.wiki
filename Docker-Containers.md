# Introduction

If you are using Docker on one of your hosts, you will be interested in the [Docker Integration](https://app.datadoghq.com/account/settings#integrations/docker). But you may also want to install the Agent or DogStatsD inside a Docker container. 

We provide 2 containers, [one for the Agent](https://github.com/DataDog/docker-dd-agent) and [one for DogStatsD only](https://github.com/DataDog/docker-dogstatsd). 

**WARNING**: It is recommended to run the Agent directly on the host as some features are missing if the Agent run inside a Docker container. To do : describe the missing features.

## Documentation

* [Agent container](https://github.com/DataDog/docker-dd-agent)
* [DogStatsD container](https://github.com/DataDog/docker-dogstatsd)
