# How to Install the Memcached PHP Extension on CentOS 7

## Step #1 Install Memcached
First, clean-up yum:

```yum clean all```

As a matter of best practice we’ll update our packages:

```yum -y update```

Installing Memcached and related packages is now as simple as running just one command:

```yum -y install memcached```

## Step #2: Configuration of the Memcached Installation

The default configuration file can be found at:

/etc/sysconfig/memcached

When started, Memcached will start on port 11211 by default per the default configuration file:

```
PORT="11211"
USER="memcached"
MAXCONN="1024"
CACHESIZE="64"
OPTIONS=""
```

To change the port (PORT), the user Memcached runs as (USER), the maximum number of allowed connections to Memcached (MAXCONN), or the cache size in megabytes (CACHESIZE), simply edit the configuration file.

EXAMPLE: If I wanted to run Memcached on port 1337, with 4GB of memory, and allow a maximum of 2,000 connections, I would change the config file as follows.

Let’s edit the configuration file:

```vim /etc/sysconfig/memcached```

```
PORT="1337"
USER="memcached"
MAXCONN="2000"
CACHESIZE="4096"
OPTIONS=""
```

Exit and save the configuration file, and then restart Memcached

```systemctl restart memcached```

## Step 3: Configure Memcached to Start on Boot
And then start Memcached:

```systemctl start memcached```

Be sure that Memcached starts at boot:

```systemctl enable memcached```

To check the status of Memcached:

```systemctl status memcached```

To stop Memcached:

```systemctl stop memcached```

Source: https://www.liquidweb.com/kb/how-to-install-memcached-on-centos-7/