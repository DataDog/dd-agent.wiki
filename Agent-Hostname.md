The Agent determines its `hostname` (i.e. the `hostname` displayed on the Agent's info page) by picking the first valid value among, in order:
* the hostname defined in `datadog.conf`
* the GCE instance name
* the docker hostname from the `docker info` command (new in `5.7.0`)
* the hostname provided by the OS
* the EC2 default hostname
* the value returned by python's [`socket.gethostname`](https://docs.python.org/2/library/socket.html#socket.gethostname)

The canonical name is then picked according to the rules described in http://docs.datadoghq.com/hostnames/