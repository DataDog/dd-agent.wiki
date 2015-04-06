Please go to our [Knowledge base](https://datadog.zendesk.com/hc/en-us/sections/200766955-Troubleshooting) for more details.

## Check agent version
To get your agent version there are several solutions, here are a few you can try:
* If you are using a package manager
  * `dpkg -s datadog-agent | grep -E 'Status|Version'` for APT based systems
  * `rpm -q datadog-agent` for RPM based systems