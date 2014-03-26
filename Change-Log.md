
## The agent change log has a [new location](https://github.com/DataDog/dd-agent/blob/master/CHANGELOG.md)!










## [v4.1.0](https://github.com/DataDog/dd-agent/compare/4.0.2...4.1.0) - 2014/02/04

### Integrations affected
* PostgreSQL
* ElasticSearch
* Lighttpd
* Nginx
* HAProxy
* MongoDB
* Redis
* Varnish
* Couchbase

### New features
* Support for older versions of psycopg2
* New tool to help configuring JMX Checks: See http://docs.datadoghq.com/integrations/java/
* Add basic authentication to Couchbase check [#787](https://github.com/DataDog/dd-agent/issues/787)
* Add basic authentication to ElasticSearch check [#806](https://github.com/DataDog/dd-agent/issues/806)
* Add basic authentication to Lighttpd check
* Add basic authentication to Nginx check
* Calculate used session percentage in HAProxy check [#752](https://github.com/DataDog/dd-agent/pull/752) (Thanks to [@walkeran](https://github.com/walkeran))
* Add an HAProxy metric that counts the number of active backends [#729](https://github.com/DataDog/dd-agent/issues/729)
* Turn SSL validation in http check into an option [#770](https://github.com/DataDog/dd-agent/issues/770)
* Include tags in http service check [#780](https://github.com/DataDog/dd-agent/pull/780)
* Add more metrics to MongoDB check for newer versions of MongoDB [#735](https://github.com/DataDog/dd-agent/issues/735)
* Support multiple mongo instances in MongoDB check [08be06f4c](https://github.com/DataDog/dd-agent/commit/b860bdfa2d8e81131204a187bdd9c3908be06f4c)
* Add more metrics to MySQL check [#72](https://github.com/DataDog/dd-agent/pull/726) (Thanks to [@skingry](https://github.com/skingry) and [@ronaldbradford](https://github.com/ronaldbradford))
* Add per-table metrics to Postgresql check [#760](https://github.com/DataDog/dd-agent/pull/760)
* Add more metrics in process check with newer version of psutil
* Allow configuration of the Redis check using a unix socket path [#730](https://github.com/DataDog/dd-agent/issues/730)
* Allow multiple instances of Varnish check [#490](https://github.com/DataDog/dd-agent/issues/490)
* Add the ability to add tags to an elasticsearch instance [#790](https://github.com/DataDog/dd-agent/pull/790) (Thanks to [@clly](https://github.com/clly))




### Bug Fixes
* Fix automatic start of the Agent on Windows [acf368c](https://github.com/DataDog/dd-agent/commit/5877fdf0f18911c9ead6c101d24b31f19acf368c)
* Fix Gunicorn check issue where it was failing to identify the process in some cases [#706](https://github.com/DataDog/dd-agent/issues/706)
* Don’t fail on archived builds in Jenkins check [#766](https://github.com/DataDog/dd-agent/pull/766) (Thanks [@imlucas](https://github.com/imlucas))


## [v4.0.2](https://github.com/DataDog/dd-agent/compare/4.0.0...4.0.2) (Windows only) - 2014/01/08
### Note
* This Release is for Windows only

### Bug Fixes
* Fix WMI Check



## [v4.0.1](https://github.com/DataDog/dd-agent/compare/4.0.0...4.0.1) (Linux or Source Install only) - 2013/12/17
### Note
* This Release is for Linux or Source Install only

### Bug Fixes
* Fix Postgresql check that was sending bad values in some cases.
* Fix replication lag calculation in MySql check.



## [v4.0.0](https://github.com/DataDog/dd-agent/compare/3.10.1...4.0.0) All Platforms - 2013/12/16

See platform-specific pages for detailed changes:

- [[Agent 4.0.0 for Linux , Mac OS and FreeBSD]]
- [[Agent 4.0.0 for Windows]]

## [v3.10.1](https://github.com/DataDog/dd-agent/compare/3.10.0...3.10.1) (Linux or Source Install only) - 2013.11.06
### Note
* This Release is for Linux or Source Install only

### Bug Fixes
* Fix Mongo Integration for newer versions of MongoDB [#677](https://github.com/DataDog/dd-agent/issues/677)
* Fix memory metrics for Mac Os X Mavericks
* Fix tagging issues for HTTP Check [8ab75](d1e09e3605f7c09177c5a6fb4f3e2b86a698ab75)
* Fix local issues  [4230](https://github.com/DataDog/dd-agent/commit/0d41c241a763bf8edbbb3419cda43f3ba1ad4230)

## [v3.11.0](https://github.com/DataDog/dd-agent/compare/3.9.3...3.11.0) (Windows Only) - 2013.10.08

### Note
* This Release is for Windows Only

### Integrations Affected
* Cassandra
* Tomcat
* ActiveMQ
* SolR
* Java
* MySQL
* Riak

### New Features
* Make Cassandra, Tomcat, ActiveMQ, SolR, Java and MySQL integrations work on Windows
* Make pup work on Windows
* Add an additional metric to the Nginx integration [#665](https://github.com/DataDog/dd-agent/pull/665) (Thanks to [@dcrosta](https://github.com/dcrosta))
* Add additional metrics to Riak metrics [#643](https://github.com/DataDog/dd-agent/pull/643) (Thanks to [@stefan-mees](https://github.com/stefan-mees))

### Bug fixes
* Fix Service checks on Windows  [#632](https://github.com/DataDog/dd-agent/issues/632)

## [v3.9.3](https://github.com/DataDog/dd-agent/compare/3.9.2...3.9.3) (Windows Only) - 2013.09.11

### Integrations Affected
* SQL Server

### New Features
*  Allow optional custom tags in SQL Server check ([#654](https://github.com/DataDog/dd-agent/pull/654
))

### Bug fixes
* Fix log file location on Windows XP


## [v3.10.0](https://github.com/DataDog/dd-agent/compare/3.9.0...3.10.0) (Linux or Source Install only) - 2013.09.06 


### Integrations Affected
* HTTP Check
* Mongo
* MySQL
* Network
* Process

### New Features
* GUnicorn check [#619](https://github.com/DataDog/dd-agent/pull/619)
* Dogstatsd Autorestart [#624](https://github.com/DataDog/dd-agent/pull/624)
* Add tags to metrics collected by the HTTP Check  [#647](https://github.com/DataDog/dd-agent/pull/647) (Thanks to [@ordenull](https://github.com/ordenull))
* Allow MySQL check configuration via a MySQL config file [#590](https://github.com/DataDog/dd-agent/pull/590) (Thanks to [@micktwomey](https://github.com/micktwomey))
* Filter disk, io & network metrics by device [#615](https://github.com/DataDog/dd-agent/pull/615)
* Collect metrics from the MongoDB database selected in the connection string [#657](https://github.com/DataDog/dd-agent/pull/657)
* Add CPU and thread utilisation metrics to the Process check [#646](https://github.com/DataDog/dd-agent/pull/646) (Thanks to [@morskoyzmey](https://github.com/morskoyzmey))

### Bug fixes
* Add a timeout to the Mongo connection [#627](https://github.com/DataDog/dd-agent/issues/627)


## [v3.9.2](https://github.com/DataDog/dd-agent/compare/3.9.1...3.9.2) (Windows Only) - 2013.08.29

### Integrations Affected
* SQL Server

### New Features
* Default SQL Server to integrated security if no username/password is provided ([#622](https://github.com/DataDog/dd-agent/pull/622
))(Thanks to [@jamescrowley](https://github.com/jamescrowley)) 
* Allow skipping ssl certificate validation (useful when the agent runs behind haproxy)  ([#641](https://github.com/DataDog/dd-agent/issues/641))

### Bug fixes
* Fix proxy support on Windows
* Better management of config files with the GUI


## [v3.9.1](https://github.com/DataDog/dd-agent/compare/3.9.0...3.9.1) (Windows Only) - 2013.08.19

### Integrations Affected
* SQL Server
* IIS

### New Features
* Add a Management GUI to the Windows Agent for service and check management
* Log to a log file (located in C:\ProgramData\Datadog\logs )
* Create shortcuts in the Start Menu

### Bug fixes
* Fix status page
* Fix logging in the event viewer and only logs errors ([#496](https://github.com/DataDog/dd-agent/issues/496))
* Add debug info in the sql server check ([#608](https://github.com/DataDog/dd-agent/issues/608))
* IIS: By default use _Total, but allow a configurable list of sites ([6885a97bc](https://github.com/DataDog/dd-agent/commit/00053a5397581d88f29803e3f3e01276885a97bc))


## [v3.9.0](https://github.com/DataDog/dd-agent/compare/3.8.0...3.9.0) (major) - 2013.08.05

### Integrations Affected
* HDFS
* Postgres
* MySQL
* Jenkins
* Nginx
* RedisDB

### New Features
* New HDFS check added ([#551](https://github.com/DataDog/dd-agent/pull/551)) (thanks to @dcrosta)
* New Directory check added ([#581](https://github.com/DataDog/dd-agent/pull/581)) (thanks to @brettlangdon)
* Events can now be sent to the Agent DogStatsD server from supported client libraries ([#532](https://github.com/DataDog/dd-agent/pull/532))
* HTTP check now supports custom headers ([#541](https://github.com/DataDog/dd-agent/issues/541)) (thanks to @tomduckering)
* Optional `response_time` metric has been added to TCP and HTTP checks
* `info` command will exit with a non-zero value when errors were displayed by the command
* Basic Jenkins metrics are now collected by Jenkins check ([#567](https://github.com/DataDog/dd-agent/issues/567))
* A non-default port can now be specified in the MySQL check ([#575](https://github.com/DataDog/dd-agent/issues/575))
* Logs now follow The BSD syslog Protocol ([#577](https://github.com/DataDog/dd-agent/issues/577))


### Bug Fixes
* Expat XML Parser dependency is now installed by SmartOS Agent installation script ([#450](https://github.com/DataDog/dd-agent/issues/450))
* Fix collection of Postgres `rollbacks` metric
* Fix Postgres integration crashing when tags are None
* Fix version detection in MySQL check ([#558](https://github.com/DataDog/dd-agent/issues/558))
* MySQL InnoDB metrics are now only collected with InnoDB is enabled ([#566](https://github.com/DataDog/dd-agent/issues/566))
* The source `status` and `info` commands will no longer attempt to start the Agent ([#512](https://github.com/DataDog/dd-agent/issues/512))
* Upon a failed EC2 metadata lookup, the last successfully collected metadata will now be report ([#554](https://github.com/DataDog/dd-agent/issues/554))
* Nginx check no longer asserts number of connections ([#569](https://github.com/DataDog/dd-agent/issues/569))
* Deb and RPM `start` command will now poll the Agent status when starting instead of waiting a fixed amount of time ([#582](https://github.com/DataDog/dd-agent/issues/582))
* RedisDB check will now cast a parsed port to an integer ([#600](https://github.com/DataDog/dd-agent/pull/600))
* `supervisord` location is no longer hardcoded on Debian ([#580](https://github.com/DataDog/dd-agent/issues/580)) (Thanks to @mastrolinux) 


## [v 3.8.0](https://github.com/DataDog/dd-agent/compare/3.7.2...3.8.0) (major) - 2013.06.19

### New Features
* Add status command to Debian
* Debian version now uses its own supervisor config instead of using the system config
* Add `-v` option to info command, which currently gives stack traces for errors that occurred during checks
* Add I/O metrics to OS X ([#131](https://github.com/DataDog/dd-agent/issues/131))

### Bug fixes
* Log exception when dogstatsd server fails to start
([#480](https://github.com/DataDog/dd-agent/issues/480))
* Fix `Error: Invalid user name dd-agent` appearing during source install ([#521](https://github.com/DataDog/dd-agent/issues/521))
* Debian and Red Hat init.d scripts now verify that `/etc/dd-agent/datadog.conf` is present before launching supervisor([#544](https://github.com/DataDog/dd-agent/issues/544))
* Fix AttributeErrors for `timeout_event` and `status_code_event` in Riak check ([#546](https://github.com/DataDog/dd-agent/pull/546))


## [v 3.7.2](https://github.com/DataDog/dd-agent/compare/3.7.1...3.7.2) (minor) - 2013.05.22

### Bug fixes
* Fix redis check when used with additional tags ([#515](https://github.com/DataDog/dd-agent/issues/515))

## [v 3.7.1](https://github.com/DataDog/dd-agent/compare/3.7.0...3.7.1) (minor) - 2013.05.21

### New Features
* Add basic auth support for apache check
([#410](https://github.com/DataDog/dd-agent/issues/410))
* Support any redis parameter during the connection
([#276](https://github.com/DataDog/dd-agent/issues/276))
* Better launching script for source install

### Bug fixes
* Fix process check (Missing import and support version 0.4 of psutil) ([#502](https://github.com/DataDog/dd-agent/issues/502))
* Fix JVM Heap issue when launching java process ( Disable memory consumption watcher by default) ([#507](https://github.com/DataDog/dd-agent/issues/507))
* Info page shows errors when failing to initialize a check.d ([#427](https://github.com/DataDog/dd-agent/issues/427))
* Added file option to supervisorctl stop arg too 
([#498](https://github.com/DataDog/dd-agent/pull/498)) (Thanks to [@mastrolinux](https://github.com/mastrolinux))
* Fix mysql version detection
([#501](https://github.com/DataDog/dd-agent/issues/501))

## [v 3.7.0](https://github.com/DataDog/dd-agent/compare/3.6.4...3.7.0) (major) - 2013.05.08

### New Features
* Restart the agent if it uses too much memory ([#426](https://github.com/DataDog/dd-agent/pull/429)) (Thanks to [@echohead](https://github.com/echohead))
* Port Memcache to checks.d ([#390](https://github.com/DataDog/dd-agent/pull/439))
* Add a process memory check ([#434](https://github.com/DataDog/dd-agent/pull/434)) (Thanks to [@mastrolinux](https://github.com/mastrolinux))
* Add a gearman check ([#435](https://github.com/DataDog/dd-agent/pull/429)) (Thanks to [@CaptTofu](https://github.com/CaptTofu))
* Add a Web Info Page to check the status of the agent (http://localhost:17125/status) ([#483](https://github.com/DataDog/dd-agent/pull/483))
* Create an info page for the source install ([#481](https://github.com/DataDog/dd-agent/pull/481))
* Add a “warning” method to the AgentCheck class that will display warnings in the info page 


### Bug fixes
* Customizable Java directory for JMX Checks ([#472](https://github.com/DataDog/dd-agent/issues/472))
* Do not try to write logs in /var/log when using the source install
([#478](https://github.com/DataDog/dd-agent/issues/478))
* Use a Unix socket in supervisor for the source installation
* Display more information when the agent stops because there is no valid hostname
([#475](https://github.com/DataDog/dd-agent/issues/475))

## [v 3.6.4](https://github.com/DataDog/dd-agent/compare/3.6.3...3.6.4) (minor, Windows only) - 2013.04.25

### Bug fixes
* IIS: Use Total metrics and calculate rates in the Agent instead of using PerSec metrics. ([#465](https://github.com/DataDog/dd-agent/pull/465))
* IIS: Optionally give a list of sites to pull metrics from, defaulting to all.

## [v 3.6.3](https://github.com/DataDog/dd-agent/compare/3.6.2...3.6.3) (minor) - 2013.04.14

### Bug fixes
* Customizable field names for cacti check ([#404](https://github.com/DataDog/dd-agent/issues/404))
* Enable replication monitoring by default for old style check configuration for mysql
* Always collect metrics for config specified queues/nodes for rabbitmq

## [v 3.6.2](https://github.com/DataDog/dd-agent/compare/3.6.1...3.6.2) (minor) - 2013.04.05

### New features
* Port MySQL to checks.d ([#408](https://github.com/DataDog/dd-agent/pull/408)) (Thanks to [@CaptTofu](https://github.com/CaptTofu))
* Add KyotoTycoon Check ([#426](https://github.com/DataDog/dd-agent/pull/426)) (Thanks to [@dcrosta](https://github.com/dcrosta))
* Add command line option to run a particular agent check ([#408](https://github.com/DataDog/dd-agent/pull/417)) 

### Bug fixes
* Force include elementtree.ElementTree in Windows install ([#423](https://github.com/DataDog/dd-agent/issues/423))
* Fix elasticsearch check for version < 0.19 ([#419](https://github.com/DataDog/dd-agent/issues/419))
* Disable HAProxy events by default
* Aggregate RabbitMq Metrics over queues and nodes
* Better hostname detection
* Fix broken json serialization in centos5 ([#422](https://github.com/DataDog/dd-agent/issues/422))

## [v 3.6.1](https://github.com/DataDog/dd-agent/compare/3.6.0...3.6.1) (minor) - 2013.03.21

### New features
* Port Jenkins to checks.d
* Lighttpd check now supports Lighttpd 2.0 ([#412](https://github.com/DataDog/dd-agent/pull/412)) (Thanks to [@brettlangdon](https://github.com/brettlangdon))
* Additional configurable checks.d directory ([#413](https://github.com/DataDog/dd-agent/pull/413)) (Thanks to [@brettlangdon](https://github.com/brettlangdon))


### Bug fixes
* Better Jenkins check performance (reduce CPU consumption) ([#402](https://github.com/DataDog/dd-agent/issues/402))
* Fix Graphite listener ([#415](https://github.com/DataDog/dd-agent/issues/415))
* Less logging for pup ([#414](https://github.com/DataDog/dd-agent/issues/414))


## [v 3.6.0](https://github.com/DataDog/dd-agent/compare/3.5.1...3.6.0) (major) - 2013.03.13

### New features

* The agent can now run behind a web proxy ([#377](https://github.com/DataDog/dd-agent/pull/377))
* MongoDB now supports multiple instances running on the same host ([#397](https://github.com/DataDog/dd-agent/pull/397))
* Additional network metrics ([#396](https://github.com/DataDog/dd-agent/pull/396))
* lighttpd check ([#385](https://github.com/DataDog/dd-agent/pull/385))
* Allow pup to bind to a specific interface ([#394](https://github.com/DataDog/dd-agent/pull/394)). Thanks to @shamada-kuuluu
* Add a partial response in HTTP Check ([#375](https://github.com/DataDog/dd-agent/pull/375)). Thanks to @dcrosta
* WMI checks support advanced configuration ([#359](https://github.com/DataDog/dd-agent/pull/359))
* More reliable and consistent hostname detection ([84e715c](https://github.com/DataDog/dd-agent/commit/84e715c90d806f92667640d5647bc07194b36d71))

### Bug fixes
* Better retry handling for JMX checks ([#369](https://github.com/DataDog/dd-agent/issues/369))
* Fix JMX Python 2.4 support
([#401](https://github.com/DataDog/dd-agent/issues/401))

## [v 3.5.1](https://github.com/DataDog/dd-agent/compare/3.5.0...3.5.1) (minor)
This is a **RedHat-only** release.

### Bug fixes

* Fix dogstatsd crash on RedHat 5.x and its derivatives ([#381](https://github.com/DataDog/dd-agent/pull/381))

## [v 3.5.0](https://github.com/DataDog/dd-agent/compare/3.4.4...3.5.0) (major)

### New features

* Logging overhaul: Consistent locations in `/var/log/datadog/`, defaults to INFO level ([#297](https://github.com/DataDog/dd-agent/pull/297))
* Add more memcached metrics ([#283](https://github.com/DataDog/dd-agent/pull/283)). Thanks to @jkoppe
* RabbitMQ integration ([#330](https://github.com/DataDog/dd-agent/pull/330)). Thanks to @brettlangdon
* Riak integration ([#332](https://github.com/DataDog/dd-agent/pull/332)). Thanks to @stefan-mees
* Allow source file and line in Cassandra system.log. ([#307](https://github.com/DataDog/dd-agent/pull/307))
* Port CouchDB and ElasticSearch to checks.d ([#311](https://github.com/DataDog/dd-agent/pull/311))
* New System Metrics: `system.mem.pct_usable` and `system.swap.pct_free` ([#334](https://github.com/DataDog/dd-agent/pull/334))
* SmartOS support (see [the agent setup page](https://app.datadoghq.com/account/settings#agent))
* Invoke custom emitters from the forwarder, instead of the agent, to capture statsd output ([#271](https://github.com/DataDog/dd-agent/pull/272). Thanks to @charles-dyfis-net) 
* Allow strings to be elements in dogstatsd sets ([#300](https://github.com/DataDog/dd-agent/issues/326))

### Bug fixes

* Limit the number of threads used by service checks ([#351](https://github.com/DataDog/dd-agent/issues/351))
* Better JMX performance ([#313](https://github.com/DataDog/dd-agent/issues/313), [#348](https://github.com/DataDog/dd-agent/issues/348))
* Fix names of some Apache metrics ([#326](https://github.com/DataDog/dd-agent/issues/326))

## [v 3.4.4](https://github.com/DataDog/dd-agent/compare/3.4.3...3.4.4) (minor)

### Bug fixes

* Fix memory leaks in redis check, and potentially in custom checks.d checks that supply duplicate tags ([#325](https://github.com/DataDog/dd-agent/issues/325))
* Fix mongo auth issue ([#318](https://github.com/DataDog/dd-agent/issues/318))
* Add configurable socket timeout to zookeeper check ([#310](https://github.com/DataDog/dd-agent/issues/310))

## [v 3.4.3](https://github.com/DataDog/dd-agent/compare/3.4.2...3.4.3) (minor)

### Bug fixes

* Fix memory leaks in memcache check ([#278](https://github.com/DataDog/dd-agent/issues/278))
* Fix umask issue ([#293](https://github.com/DataDog/dd-agent/issues/293))
* Fix bad error message in CentOS 5 installation ([#320](https://github.com/DataDog/dd-agent/issues/320))

## [v 3.4.2](https://github.com/DataDog/dd-agent/compare/3.4.1...3.4.2) (minor)

**If you're having issues upgrading, please read the [upgrade notes](https://github.com/DataDog/dd-agent/wiki/Upgrade-Notes)**

### New Features

* Check multiple Cassandra, Tomcat and Solr instances per host
* Added a `JMXCheck` base class which can be used to easily track metrics from services that support JMX.

### Bug Fixes

* Create `/etc/dd-agent/conf.d` on install
* Reduce verbosity of the logs

## [v 3.4.1](https://github.com/DataDog/dd-agent/compare/3.4.0...3.4.1) (minor)

### New Features

* Added an `info` command  (`sudo /etc/init.d/datadog-agent info`) which prints status info about the agent processes.
* Added a check for [Zookeeper](http://zookeeper.apache.org/).

### Bug Fixes

* Fixes packaging bugs introduced in 3.4.0.
* Agents installed with RPM will restart on upgrade (starting with the next version).
* Fixed normalized counter rounding error.
* By default, don't open ports other than localhost.


## [v 3.4.0](https://github.com/DataDog/dd-agent/compare/3.3.0...3.4.0) (major) - 2012.11.28

### New Features

* Added FreeBSD support, thanks to @loris.
* Removed `datadog-agent` and `datadog-agent-base` dependencies. Now you only install one package per machine (instructions are the same).
* The agent now compresses payloads sent over the wire.
* Allow custom `PYTHONPATH` in checks.d config (#227)
* Added new Redis metrics.
* Added normalized load, that is load per cpu.
* Port Apache, NginX and Varnish checks to checks.d.

### Bug Fixes

* #290, #291 - disable non-local traffic by default, suppress stack traces in 404s
* #257 - More useful Apache rates not averaged from the beginning of time.
* #277 - Run dogstatsd on older debian boxes.
* #245 - Expire counter values.
* #261 - Fix Windows checks.d location lookup.
* #253 - Sum Dogstream counters.
* Improved dogstatsd performance.
* Stylistic code improvements.

## [v 3.3.0](https://github.com/DataDog/dd-agent/compare/3.2.3...3.3.0) (major) - 2012.10.25

### New Features

* Added HTTP and TCP Service Checks ([read the docs](http://docs.datadoghq.com/guides/services_checks/))
* Added the Windows Event Log Integration
* Use the _much_ faster simplejson library, if it's available, otherwise use the standard json library.

### Bug Fixes

* Fixed disk space metrics bug
* Run dogstatsd on older OS's as well.
* Fixed host aliasing issue.
* Use a better query to get the Cacti device name.
* Ensure pup uses the same JSON parsing library as the rest of the application.

## [v 3.2.3](https://github.com/DataDog/dd-agent/compare/3.2.2...3.2.3) (minor) - 2012.10.15

### New Features

* Windows support is officially added.
* Added a SQL Server check.
* Added an IIS check.
* Track request_rate in HAProxy.
* Move DogstatsD to the `datadog-agent-base` package.

## [v 3.2.2](https://github.com/DataDog/dd-agent/compare/3.2.1...3.2.2) (minor) - 2012.10.05

### Bug fixes

* Fixes an issue with events in checks.d where only events from the last instance would be sent.

## [v 3.2.1](https://github.com/DataDog/dd-agent/compare/3.2.0...3.2.1) (minor) - 2012.10.05

### Bug fixes

* Fixes an issue with duplicate events being created in `checks.d` checks.

## [v 3.2.0](https://github.com/DataDog/dd-agent/compare/3.1.7...3.2.0) (major) - 2012.10.05

### New Features

* Add new AgentCheck interface for all future checks.
* Split checks and configuration with `checks.d`/`conf.d`.

## [v 3.1.7](https://github.com/DataDog/dd-agent/compare/3.1.6...3.1.7) (minor) - 2012.09.28

### Bug fixes

* Fixes the case where you have the `python-redis` module and the check will run with default host/port even if you don't have any redis configuration. Fixes case [#200](https://github.com/DataDog/dd-agent/issues/200).

## [v 3.1.6](https://github.com/DataDog/dd-agent/compare/3.1.5...3.1.6) (minor) - 2012.09.27

### Bug fixes

* Fixes memcached integration bug running under Python 2.4 [#201](https://github.com/DataDog/dd-agent/issues/201)
* Removes token from the Cassandra Stats, because it is not always a number. Fixes case [#202](https://github.com/DataDog/dd-agent/issues/202)

## [v 3.1.5](https://github.com/DataDog/dd-agent/compare/3.1.4...3.1.5) (minor) - 2012.09.21

### Bug fixes

* Fixes network traffic reporting bug introduced in 3.1.4. If you're running 3.1.4 we recommended that you upgrade.

## [v 3.1.4](https://github.com/DataDog/dd-agent/compare/3.1.3...3.1.4) (minor) - 2012.09.21

### New features

* memcached and nginx checks now support multiple instances per host.
* Statsd
  * Added `sets` metric type. Read the [docs](http://docs.datadoghq.com/guides/metrics/#sets).
  * Now supports multiple metrics per packet.
* Some under the hood work to support more platforms.
* Bug fixes

### Bug fixes

* Fixes invalid configuration parsing in the case of pure JVM metrics.

## v 3.1.3 (minor)

### Bug fixes

* Fixes invalid configuration parsing in the case of pure JVM metrics.

## v 3.1.2 (minor)

### New features

* Dogstream (parsing logs with dd-agent) supports parsing classes in addition to parsing functions.

## v 3.1.1 (minor)

### New features

* Multi-instance JMX check
* dogstatsd counters now send 0 for up to 10 minutes after the last increment(). They work with alerts.

### Bug fixes

* [part 1 of #165](https://github.com/DataDog/dd-agent/issues/165) dogstatsd's average is fixed
* HAProxy logging level was logging debug messages by default.

## v 3.1.0 (major)

### New features

* Deploy Pup along with the Agent (though Pup doesn't run on CentOS 5)
* Added a one line install script
* HAProxy integration

### Bug fixes

* Run the Agent on Redhat reboots
* [#150](https://github.com/DataDog/dd-agent/issues/150) - Fix Pexpect dependency
* Small fixes to the HAProxy and Elastic Search integrations.
* Fixed a couple of host aliasing issues.

### Notes

* This version depends on Supervisor version 3 instead of version 2.3.
* [changeset](https://github.com/DataDog/dd-agent/compare/3.0.5...3.1.0)

## v 3.0.5 (minor; urgent)

### Bug fixes

* Incorrect version dependencies between `datadog-agent` and `datadog-agent-base`.
* [#130](https://github.com/DataDog/dd-agent/issues/130) Fixes a crash when changing the listening port of the forwarder.

### How to upgrade from 3.0.4 on Debian and Ubuntu

When we released datadog-agent 3.0.4 we made a mistake and messed up the version dependency between packages. As a result, whenever you run `apt-get upgrade` or `apt-get dist-upgrade` and 3.0.4 is installed you may get the following error:

`E: Couldn't configure pre-depend datadog-agent-base for datadog-agent, probably a dependency cycle.`

If that's the case, don't panic: there is a simple fix. Simply run:

    sudo apt-get update
    sudo apt-get remove datadog-agent
    sudo apt-get install datadog-agent

to get the new versions up-and-running.

## v 3.0.4 (minor)

### New features

* [#112](https://github.com/DataDog/dd-agent/issues/112) Thanks to [@charles-dyfis-net](https://github.com/charles-dyfis-net), the agent supports extra `emitters`. An emitter is an output for events and metrics.
* [#117](https://github.com/DataDog/dd-agent/issues/117) Thanks to [@rl-0x0](https://github.com/rl-0x0), the agent can now parse supervisord logs and turn them into events and metrics.
* [#121](https://github.com/DataDog/dd-agent/issues/121) Thanks to [@charles-dyfis-net](https://github.com/charles-dyfis-net), the agent supports custom checks. Check out our README for more details.

## v 3.0.3 (minor)

### Bug fixes

* [#82](https://github.com/DataDog/dd-agent/issues/82) Now proudly runs on Amazon Web Services Linux.

### New features

* [#110](https://github.com/DataDog/dd-agent/issues/110) More ElasticSearch metrics

## v 3.0.2 (minor)

### Bug fixes

* [#105](https://github.com/DataDog/dd-agent/issues/105) Fix for ElasticSearch 0.18

## v 3.0.1 (minor; urgent)

### Bug fixes

* Support for ElasticSearch 0.18
* [#95](https://github.com/DataDog/dd-agent/issues/95) Fix for incorrect supervisord configuration on debian. More details [here](https://github.com/DataDog/dd-agent/wiki/How-to-fix-supervisor) to test whether you are affected.

## v 3.0.0 (major)

### New features

* [dogstatsd](http://api.datadoghq.com/guides/dogstatsd), a drop-in replacement of statsd with tagging magic, bundled with the agent. Compatible with all statsd clients.
* [#21](https://github.com/DataDog/dd-agent/issues/21) Support for ElasticSearch 0.19

## v 2.2.28 (minor)

### New features

* [#83](https://github.com/DataDog/dd-agent/issues/83) Support authenticated connections to redis. Simply use the following stanza in `/etc/dd-agent/datadog.conf` to support multiple servers

    redis_urls: host:port, password@host:port

## v 2.2.27 (minor)

### Bug fixes

* [#80](https://github.com/DataDog/dd-agent/issues/80) Agent now runs happily in locales with different radix separator

### New features

* [#73](https://github.com/DataDog/dd-agent/issues/73) Allow checks to record tag metrics

## v 2.2.26 (minor)

### Bug fixes

* [#76](https://github.com/DataDog/dd-agent/issues/76) Fixes nagios perfdata parsing (if templates contained brackets)

## v 2.2.25 (minor)

### Bug fixes

* [#68](https://github.com/DataDog/dd-agent/issues/68) Fixes off-by-one dog parsing error
* [#65](https://github.com/DataDog/dd-agent/issues/65) More robust uninstall script on Debian & Ubuntu

### New Features

* [#71](https://github.com/DataDog/dd-agent/issues/71) Supports for network metrics on Mac OS X
* [#62](https://github.com/DataDog/dd-agent/issues/62) Sends instance-related EC2 metadata to Datadog to enable host aliases

## v 2.2.24 (urgent)

### Bug fixes

* fixes used memory metric
* fixes mongo support on Ubuntu 11.10 (with pymongo 1.11)
* fixes IO metrics on Ubuntu 12.04 (thanks @dcrosta)

## v 2.2.23 (never published)

## v 2.2.22 (minor)

### New features

* supports Varnish 2.x

## v 2.2.21 (minor)

If you use ganglia, you want this version.

### Bug fixes

* major ganglia speedup, getting telnetlib out of the equation

## v 2.2.20 (urgent)

### Bug fixes

* fixes MongoDB support, broken in 2.2.19.

## v 2.2.19 (minor)

### Bug fixes

* varnish support is now xml-based, to not break when reading bitmap values (#42)
* less verbose errors in dogstream (#55)

### New features

* Now capturing master/slave changes in Mongo

## v 2.2.18 (urgent)

### Bug fixes

* When using `use_ec2_instance_id: yes` on a non-ec2 box, don't hang! (introduced with 2.2.17)

### New features

* Initial Varnish support

## v 2.2.17 (minor)

### Bug fixes

* On CentOS, pid was always saved in /tmp/dd-agent.pid (#51)

### Configuration change

* When running on EC2, the instance id will be used in lieu of the hostname, unless `use_ec2_instance_id` is set no `no`.

## v 2.2.16 (minor)

### New features

* Agent auto-detects the fact that it is running on Amazon EC2
* Agent supports [custom event parsers](wiki/Log-Parsing)

## v 2.2.15 (minor)

### Bug fixes

* Fixes MongoDB configuration parsing.

## v 2.2.14 (minor)

### Bug fixes

* Used memory was not reported on 2.2.12 when running the agent on Debian Lenny.
* Cacti memory is reported in MB, not in bytes.

## v 2.2.13 (skipped)

* This version was never published.

## v 2.2.12 (minor)

### Bug fixes

* Cacti check should fail gracefully if it cannot find RRD files.

## v 2.2.11 (minor)

### Bug fixes

* Prevent counters from wrapping ([#23](/DataDog/dd-agent/pull/30))
* Collect shared memory metric, accessible in Datadog via system.mem.shared.

## v 2.2.10 (minor)

### Bug fixes

* On CentOS5, when both `datadog-agent` and `datadog-agent-base` are installed, `datadog-agent-base` runs with the stock 2.4 python, which allows python modules that support integrations (e.g. mysql) to be installed with yum.

## v 2.2.9 (minor)

### New features

* Added support for [cacti](http://www.cacti.net)
* Added support for new memory metrics: `system.mem.buffers`, `system.mem.cached`, `system.mem.buffers`, `system.mem.usable`, `system.mem.total`

Details [here](https://github.com/DataDog/dd-agent/issues?milestone=1&state=closed)