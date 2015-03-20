## Notice

Old command line tools `dd-agent`, `dd-forwarder` and `dogstatsd` are deprecated as for `5.4.0`. `dd-forwarder` & `dogstatsd` will be removed in a future version, and `dd-agent` functions will be limited to `check`, `jmx` and `flare`.

# Why ?

`dd-agent`, `dd-forwarder` and `dogstatsd` are legacy commands, not needed anymore since `supervisor` directly handle the start/stop of all processes. Thus these legacy commands may display wrong status/ouput.

