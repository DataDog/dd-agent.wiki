## GitHub/commit titles

Every commit title, PR or issue should be name like the following example:
```
[category] short description of the matter
```

`category` can be:
* _core_: for the agent internals, or the common interfaces
* _dogstatsd_: for the embedded dogstatsd server
* _tests_: related to CI, integration & unit testing
* _dev_: related to development or tooling
* _check_name_: specific to one check

For descriptions, keep it short keep it meaningful. Here are few example to illustrate.

### Bad descriptions

* [mysql] mysql check does not work
* [snmp] improved snmp
* [core] refactored stuff

### Good descriptions

* [mysql] exception ValueError on mysql 5.4
* [snmp] added timeouts to snmpGet calls
* [core] add config option to common metric interface