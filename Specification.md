The specification of an apt-juju package:

## Package

### Directory layout

```
.
├── bigdata-install
├── bigdata-scaffold
├── config.json
├── debian
│   ├── bigdata.install
│   ├── changelog
│   ├── compat
│   ├── control
│   ├── copyright
│   ├── docs
│   ├── postinst
│   ├── rules
│   └── source
│       └── format
├── metadata.json
└── README.md
```

The package itself should:

* Only require `conjure` as a dependency
* Contain a `config.json` which outlines which bundles are available:

```json
{
    "name": "bigdata",
    "version": "1.0.0",
    "summary": "Juju solutions for Big Data",
    "excerpt": "Choose your big data solution for the most streamlined approach to utilizing these tools to further bolster your business.",
    "maintainer": "Ubuntu Developers <ubuntu-devel-discuss@lists.ubuntu.com>",
    "bundles": [{
        "key": "apache-core-batch-processing",
        "name": "Apache MapReduce",
        "summary": "MapReduce is a software framework for easily writing applications which process vast amounts of data in-parallel on large clusters of machines."
    }, {
        "key": "apache-hadoop-spark",
        "name": "Apache Spark",
        "summary": "Extend the core MapReduce model to include the Apache Spark execution engine and take advantage of a fast general engine for large-scale data processing."
    }, {
        "key": "realtime-syslog-analytics",
        "name": "Apache Flume/Spark/Zeppelin",
        "summary": "An end-to-end Big Data solution that enables ingestion, processing, and visualization of log data"
    }, {
        "key": "apache-hadoop-spark-zeppelin",
        "name": "Apache Spark Streaming",
        "summary": "Leverage Spark's built-in ingestion support for twitter, local data and more."
    }, {
        "key": "apache-analytics-pig",
        "name": "Data analytics with Apache Pig Latin",
        "summary": "Use Pig Latin to run analytics on your data by connecting Pig to Hadoop Core.",
        "blacklist": ["maas"]
    }, {
        "key": "apache-analytics-sql",
        "name": "Data analytics with SQL-like",
        "summary": "Connect Hive to Hadoop Core for SQL-like data analysis with a MySQL data warehouse.",
        "whitelist": ["maas"]
    }],
    "bin":  "bigdata-install",
    "recommendedCharms": [
        "glance-simplestreams-sync
    ]
}
```
* Contain a `metadata.json` which outlines what bundles/services are allowed to be deployed to specific container types:

```json
{
  "hdp-core-batch-processing": {
    "compute-node": {
      "allowed_assignment_types": ["BareMetal", "KVM"]
    },
    "hdphive": {
      "allowed_assignment_types": ["KVM", "LXC"]
    }
  },
  "data-analytics-with-sql-like": {
    "compute-node": {
      "allowed_assignment_types": ["BareMetal"]
    }
  }
}
```

During an `apt-get install <package>` a message should be displayed explaining how to continue the installation.

## UI

Will present a list of bundles to deploy, allow you to choose existing Juju controllers or create new ones and deploy the bundle. Also support for machine placement can be accessed if deploying to a MAAS cloud.

## Install

The installation portion should provide an automated deployment like the OpenStack
Installer's single install method.

The installation should also be able to detect whether an existing Juju environment
exists and make a few assumptions based on the type of environment (MAAS, Local, AWS).

If no previous juju environment exists the installation should automatically create
one defaulting to a Local/LXD installation. Could also provide a install type selection
screen to allow the user to deploy to an existing MAAS.

If bundles exist for the charm being installed provide additional install options to
deploy those bundles. For example, `sudo apt-get install mysql` could have a bundle
for High Availability so provide an option to deploy mysql in that specification.

### Dependency checking

If a package is installed that can make use of a relation that exists within a Juju environment, prompt user if they would like to make use of that relation.

For example, I installed mysql and now I'm installing ghost, we check to see that mysql is available and can be related to ghost at that point we prompt user for relation confirmation.

## Removing

Removing a package should `juju destroy-service <packagename/servicename>`.
