# DEPRECATED

This page is no longer updated and will be removed at some point in the future.

Please follow the directions located at https://app.datadoghq.com/account/settings#agent and select the correct version for your platform.

----------------------------
## DEPRECATED
Yes, it's all deprecated.

Debian and Ubuntu
==============

Add a file name `datadog.list` to your `/etc/apt/sources.list.d/` directory. Set the contents of that file to be:

    deb http://apt.datadoghq.com/ unstable main

Add Datadog's key to your `apt` keyring so that `apt-get` trusts the new repository.

    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys C7A7DA52

Once this is done you can use the new repository and download Datadog's agent.

    sudo apt-get update
    sudo apt-get install datadog-agent

Then copy `/etc/dd-agent/datadog.conf.example` into `/etc/dd-agent/datadog.conf` and plug in the API key found under the [Setup drop-down](https://app.datadoghq.com/account/settings#agent).

Finally start the agent:

    sudo /etc/init.d/datadog-agent start

RedHat and CentOS
===============
## DEPRECATED

Prerequisite
--------------

Before you install Datadog's agent, **make sure you have the EPEL repositories configured on your machine**. For more information about getting EPEL please refer to [this page](http://fedoraproject.org/wiki/EPEL#How_can_I_use_these_extra_packages.3F)

Steps
-------

To add Datadog's YUM repository, simply create the file `/etc/yum.repo.d/datadog.repo` with the contents:

    [datadog]
    name = Datadog, Inc.
    baseurl = http://yum.datadoghq.com/rpm/
    enabled=1
    gpgcheck=0

To install on a stock RedHat/CentOS 5:

    sudo rpm -Uvh http://download.fedora.redhat.com/pub/epel/5/i386/python-uuid-1.30-3.el5.noarch.rpm
    sudo yum install datadog-agent-base

If you already have python 2.6 installed you can install the agent with the following commands:

    sudo yum install datadog-agent

The python 2.6 version has a few extra features, such as resilience to dropped connections between the agent and Datadog, as well as the ability to act as a proxy for other agents.

Alternatively you can  [download](http://yum.datadoghq.com/rpm/) the agent directly.

Whether you install the rpm via yum or directly the last steps are the same.

Copy and edit the agent's configuration file:

    sudo cp /etc/dd-agent/datadog.conf.example /etc/dd-agent/datadog.conf
    sudo vim /etc/dd-agent/datadog.conf
    # Update the api key and enable sections based on the applications you want to monitor
    sudo service datadog-agent start

## DEPRECATED