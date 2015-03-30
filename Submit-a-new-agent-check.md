You wrote an agent check following this [help](http://docs.datadoghq.com/guides/agent_checks/) and you want to submit it so it can benefit to other people ? You're at the right place !

## Lint

Your code should always be clean when doing `rake lint`. The pylint configuration is not really aggressive so you're most welcome to use your own pylint config or tools like pep8 or pyflakes (we plan to plug in more restrictive stuff about that to try to keep sane defaults in the codebase).

## Tests

Almost all our checks have an integration test setup on Travis, so we are asking you to do the same to avoid bad regression and other preventable errors.

### Configure the ci for your integration test

Copy `ci/skeleton.rb` into `ci/flavor.rb`, with `flavor` being the program you check. (ie `mysql`, `memcached`, ...). Then edit the different steps:

* **before_install** is run before installation (you probably won't need to touch it)
* **install** installs the 3p software. Softwares must be installed from source in the `INTEGRATIONS_DIR` directory, so that they can be cached (see https://github.com/DataDog/dd-agent/wiki/Cache-on-Travis). For instance [postgres](https://github.com/DataDog/dd-agent/blob/e85bcb9424f217eed6d5907747644df039c4ee5d/ci/postgres.rb#L19-L33).

* **before_script** setups the software and launch it in background (configuration and start)
* **script** runs nosetests with a filter (see how to write tests)
* **cleanup** stops the software and remove unnecessary data (not running on Travis, because the buildboxes are disposable)
* **before_cache** cleans temporary files which should not be cached (logs, config, ...)
* **cache** tars and uploads the cache.


### Write your integration test

Your test cases must be written in `tests/test_flavor.py` and they must use the nose `attr` decorator to be filtered by the flavors. You should subclass `AgentCheckTest` as it is built to test metrics & service checks. (see the [couch](https://github.com/DataDog/dd-agent/blob/master/tests/test_couch.py) example)

```python
from nose.plugins.attrib import attr
from tests.common import AgentCheckTest

@attr(requires='bone')
class TestCheckBone(AgentCheckTest):
    def test_fetch(self):
```

To run the tests locally:
```bash
rake ci:run[bone]
```