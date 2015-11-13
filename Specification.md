The specification of an apt-juju package:

## Package

The package itself should:

* Add the additional ppa's/repo to support downloading jujuified packages.
* A requirement on juju, juju-local
* A global configuration for tailoring installations methods
  * Only do local installs (default)
  * Automatically connects to maas with supplied credentials
  * Any juju environment/user-setup configuration for enterprisey installations

This package should be required in all apt-juju packages. In addition installing
it directly will allow a user to `preconfigure` their installation preferences, etc
through a global `/etc/apt-juju.conf` or the like.

During an `apt-get install <package>` a `postinst` script should be executed and
bring up the UI for additional configuration.

## UI

The UI should process a list of questions pulled from the `config.yaml` of a charm.

Utilizing `config.yaml` from a charm we then decide on which configuration options
make sense to be edited and what our recommended setting would be initially.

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
