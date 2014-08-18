Prior to Agent 5.0.0, some Python dependencies needed by some checks were not bundled with the Datadog Agent.

If you are using using the Datadog Agent version < 5.0.0 and want to install the dependencies, please follow the instructions below.

* [Cacti](https://github.com/DataDog/dd-agent/wiki/Deprecated-instructions-to-install-python-dependencies-for-the-Datadog-Agent#cacti)
* [GUnicorn](https://github.com/DataDog/dd-agent/wiki/Deprecated-instructions-to-install-python-dependencies-for-the-Datadog-Agent#gunicorn)
* [HDFS](https://github.com/DataDog/dd-agent/wiki/Deprecated-instructions-to-install-python-dependencies-for-the-Datadog-Agent#hdfs)
* [Kafka](https://github.com/DataDog/dd-agent/wiki/Deprecated-instructions-to-install-python-dependencies-for-the-Datadog-Agent#kafka)
* [Memcached](https://github.com/DataDog/dd-agent/wiki/Deprecated-instructions-to-install-python-dependencies-for-the-Datadog-Agent#memcached)
* [MongoDB](https://github.com/DataDog/dd-agent/wiki/Deprecated-instructions-to-install-python-dependencies-for-the-Datadog-Agent#mongodb)
* [MySQL](https://github.com/DataDog/dd-agent/wiki/Deprecated-instructions-to-install-python-dependencies-for-the-Datadog-Agent#mysql)
* [Nagios](https://github.com/DataDog/dd-agent/wiki/Deprecated-instructions-to-install-python-dependencies-for-the-Datadog-Agent#nagios)
* [PostgreSQL](https://github.com/DataDog/dd-agent/wiki/Deprecated-instructions-to-install-python-dependencies-for-the-Datadog-Agent#postgresql)
* [Redis](https://github.com/DataDog/dd-agent/wiki/Deprecated-instructions-to-install-python-dependencies-for-the-Datadog-Agent#redis)

## Cacti
<ol>
    <li>Install the python MySQL module on your Cacti server
      <br/>On Debian &amp; Ubuntu
        <pre class="linux"><code>sudo apt-get install python-mysqldb</code></pre>

    <pre class="verification"><code>python -c "import MySQLdb" |& grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing MySQLdb python module&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mpython module - OK&#92;033[0m"</code></pre>

      On RedHat &amp; CentOS
    <pre class="linux"><code>sudo yum install -y MySQL-python</code></pre>

    <pre class="verification"><code>python -c "import MySQLdb" 2>&1 | grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing MySQLdb python module&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mpython module - OK&#92;033[0m"</code></pre>
     </li>

    <li>Install the python RRDtool module on your Cacti server
      <br/>On Debian &amp; Ubuntu
        <pre class="linux"><code>sudo apt-get install python-rrdtool</code></pre>

    <pre class="verification"><code>python -c "import rrdtool" |& grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing rrdtool python module&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mpython module - OK&#92;033[0m"</code></pre>

      On RedHat &amp; CentOS
    <pre class="linux"><code>sudo yum install rrdtool-python</code></pre>

    <pre class="verification"><code>python -c "import MySQLdb" 2>&1 | grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing MySQLdb python module&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mpython module - OK&#92;033[0m"</code></pre>
     </li>
</ol>

## GUnicorn
<ol>
  <li><b>Install the <a href="https://code.google.com/p/psutil">psutil</a> Python library</b></li>
</ol>

## HDFS
<ol>
  <li>Install the Python Snakebite module on your server running the Agent.<br/>
      If you're using a package installation, be sure that you have <code>python-setuptools</code>, then run:
    <pre class="linux"><code>sudo easy_install snakebite</code></pre>
      On a source install
    <pre class="linux"><code>cd ~/.datadog-agent
. venv/bin/activate
pip install snakebite</code></pre>
    For more details about installing the Python module, refer to the <a href="https://github.com/spotify/snakebite" target="_blank">Snakebite documentation</a>.
  </li>
</ol>

## Kafka
<ol>
    <li>Install the required Kafka and Zookeeper libraries on your server.</li>

    <ol>
        <li>Install pip if you don't have it already.
            <br /><em>On Debian &amp; Ubuntu</em>
            <pre class="linux"><code>sudo apt-get install python-pip</code></pre>
            <pre class="verification"><code>which pip >/dev/null && &#92;
echo -e "&#92;033[0;32mpip install - OK&#92;033[0m" || &#92;
echo -e "&#92;033[0;31mMissing pip binary - Failure&#92;033[0m"</code></pre>

            <em>On CentOS &amp; RedHat</em>
            <pre class="linux"><code>sudo yum install python-pip</code></pre>
            <pre class="verification"><code>which pip >/dev/null && &#92;
echo -e "&#92;033[0;32mpip install - OK&#92;033[0m" || &#92;
echo -e "&#92;033[0;31mMissing pip binary - Failure&#92;033[0m"</code></pre>
        </li>
        <li>Install the Kazoo Zookeeper library.
            <pre class="linux"><code>sudo pip install kazoo</code></pre>
<pre class="verification"><code>python -c "import kazoo" |& grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing kazoo python module - Failure&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mkazoo python module - OK&#92;033[0m"</code></pre>
        </li>
        <li>Install Kafka Python library, pinned to a specific version.
            <pre class="linux"><code>sudo pip install git+https://github.com/mumrah/kafka-python@61a0cb6f83e36172e2926c7c6813c7a56c857acc</code></pre>
            <pre class="verification"><code>python -c "import kafka" |& grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing kafka python module - Failure&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mkafka python module - OK&#92;033[0m"</code></pre>
        </li>
    </ol>
</ol>

## Memcached
<ol>
  <li>Install the <code>python-memcache</code> module on your Memcached server
    <br/>On Debian &amp; Ubuntu
    <pre class="linux"><code>sudo apt-get install python-memcache</code></pre>
    <pre class="verification"><code>python -c "import memcache" 2>&1 | grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing memcache python module - Failure&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mpython memcache module - OK&#92;033[0m"</code></pre>
    
    <br/>On Centos &amp; RedHat
    <pre class="linux"><code>sudo yum install python-memcached</code></pre>

    <pre class="verification"><code>python -c "import memcache" 2>&1 | grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing memcached python module - Failure&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mpython memcache module - OK&#92;033[0m"</code></pre>
  </li>
</ol>

## MongoDB
<ol>
  <li>Install the Python MongoDB module on your MongoDB server
    <pre class="linux"><code>sudo easy_install -U pymongo</code></pre>
    <pre class="verification"><code>python -c "import pymongo" 2>&1 | grep ImportError && &#92;
echo -e "&#92;033[0;31mpymongo python module - Missing&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mpymongo python module - OK&#92;033[0m"</code></pre>
    For more details about installing the Python module, refer to the <a href="http://api.mongodb.org/python/current/installation.html" target="_blank">pymongo documentation</a>.
  </li>
</ol>

## MySQL
<ol>
    <li>Install the <code>python-mysqldb</code> module on your MySQL server
      <br/>On Debian &amp; Ubuntu
        <pre class="linux"><code>sudo apt-get install python-mysqldb</code></pre>

	<pre class="verification"><code>python -c "import MySQLdb" |& grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing MySQLdb python module&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mpython module - OK&#92;033[0m"</code></pre>

      On RedHat &amp; CentOS
	<pre class="linux"><code>sudo yum install MySQL-python</code></pre>
	<pre class="verification"><code>python -c "import MySQLdb" |& grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing MySQLdb python module&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mpython module - OK&#92;033[0m"</code></pre>
     </li>
</ol>

## Nagios
<ol>
    <li>Find the Nagios log on your server. (Usually <em>/var/log/nagios3/nagios.log</em>)
        <pre class="linux"><code>sudo find /etc -type f -name nagios.cfg -exec grep log_file {} \;</code></pre></li>
    <li>Configure the Datadog Agent to access Nagios
<br />Edit /etc/dd-agent/datadog.conf and add:
        <pre class="linux"><code>nagios_log: /var/log/nagios3/nagios.log</code></pre></li>
</ol>

## PostgreSQL
<ol>
  <li>Install the <code>python-psycopg2</code> module on your PostgreSQL server
    <br/>On Debian &amp; Ubuntu
    <pre class="linux"><code>sudo apt-get install python-psycopg2</code></pre>
    <pre class="verification"><code>python -c "import psycopg2" |& grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing postgres python module - Failure&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mpython module - OK&#92;033[0m"</code></pre>
    
    <br/>On Centos &amp; RedHat
    <pre class="linux"><code>sudo yum install python-psycopg2</code></pre>

    <pre class="verification"><code>python -c "import psycopg2" |& grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing postgres python module - Failure&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mpython module - OK&#92;033[0m"</code></pre>
  </li>
</ol>

## Redis
<ol>
  <li>Install the <code>python-redis</code> module on your Redis server
    <br/>On Debian &amp; Ubuntu
      <pre class="linux"><code>sudo apt-get install python-redis</code></pre>

      <pre class="verification"><code>python -c "import redis" |& grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing redis python module - Failure&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mredis python module - OK&#92;033[0m"</code></pre>

      On RedHat/CentOS 5
	<pre class="linux"><code>wget http://dl.fedoraproject.org/pub/epel/5/i386/epel-release-5-4.noarch.rpm
sudo yum localinstall epel-release-5-4.noarch.rpm
wget http://dl.fedoraproject.org/pub/epel/5/i386/python-redis-2.0.0-2.el5.noarch.rpm
sudo yum localinstall python-redis-2.0.0-2.el5.noarch.rpm</code></pre>

	<pre class="verification"><code>python2.6 -c "import redis" 2>&1 | grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing redis python module - Failure&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mredis python module - OK&#92;033[0m"</code></pre>

      On RedHat/CentOS 6
	<pre class="linux"><code>wget http://dl.fedoraproject.org/pub/epel/6/i386/python-redis-2.0.0-1.el6.noarch.rpm
sudo yum localinstall python-redis-2.0.0-1.el6.noarch.rpm</code></pre>

	<pre class="verification"><code>python2.6 -c "import redis" 2>&1 | grep ImportError && &#92;
echo -e "&#92;033[0;31mMissing redis python module - Failure&#92;033[0m" || &#92;
echo -e "&#92;033[0;32mredis python module - OK&#92;033[0m"</code></pre>


<br/><strong>Note</strong>: There is a <a href="https://github.com/andymccurdy/redis-py/issues/293">known issue</a> with python-redis 2.0.0 that causes it to fail on running <code>redis-cli info</code> on a slave. If you are going to be capturing metrics from a redis slave, it's recommended that you use <code>easy_install</code> to get the latest version:
</ol>
