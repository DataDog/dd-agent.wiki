# System check

System checks are implemented per OS:
* [*Nix](https://github.com/DataDog/dd-agent/blob/4.0.1/checks/system/unix.py)
* [Windows](https://github.com/DataDog/dd-agent/blob/4.0.1/checks/system/win32.py)

## Memory

We pull system.mem.free directly from what the OS gives us, and we precompute `system.mem.used` as `system.mem.total` - `system.mem.free`. To exclude cached memory, you can subtract cached from the used:

```
avg:system.mem.used{host:myhost} - avg:system.mem.cached{host:myhost}
```

We also provide a convenience metric called `system.mem.usable`, which is the sum of free, buffered and cached, with the assumption that the OS will give up buffered and cached memory to other apps that need it if necessary. That metric is also available as a percentage as `system.mem.pct_usable`, which is useful for alerting on.

If you're interested in seeing how we compute these memory metrics, this is a link to the [code](https://github.com/DataDog/dd-agent/blob/4.0.1/checks/system/unix.py#L515-L526)


