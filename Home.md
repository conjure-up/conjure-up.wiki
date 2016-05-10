# Conjure

Uses Juju 2.0 heavily for deploying bundles to various clouds.

## Bugs against Juju

These are bugs reported against Juju that are affecting this project:

https://bugs.launchpad.net/juju-core/+bugs?field.tag=conjure

# Conjure-up spells as bundle metadata

We plan to support 'conjure-enabled' Juju bundles on the Charm Store.
This will involve adding a directory with conjure metadata to the bundle pushed to the charm store.

Look, here's a page for the design of that metadata: [[BundleSpellMetadata]]

## Examples of using conjure-up with charm store support

### curated .deb spells
conjure-up will have a list of special-cased spells it expects to find packages for.

`conjure-up openstack`

This looks in `/usr/share/openstack/` for a spell directory, which will have been installed by the openstack package we curate. If it's not found, it will try to install that package.

### non-packaged spell names and search terms

`conjure-up medium-data`

If the argument isn't recognized as a curated package, it will be turned into a charm store search.
The search will find all bundles that are marked in their metadata as being conjure-up-enabled, and that also have the 'medium-data' spell name in their metadata -- this is not tags, it'll be a conjure-up specific set of fields in the charm store extra-info metadata.

Every conjure-up-enabled bundle that has `spell-name=medium-data` will be displayed in the UI as 'variants' of the `medium-data spell`. There will be no explicit charm store entity called `medium-data`.

### specific bundles using charm store IDs or arbitrary zip files

`conjure-up cs:~adam-stokes/ghost`

This will detect that it's a charm store ID and just go grab the bundle at that ID and try to read charm metadata. No searching is done, if there's no metadata it'll just complain.

`conjure-up my-test-conjurebundle.zip`

If the argument ends in .zip and the file name exists, conjure-up will just unzip that file and try to use its metadata. If it doesn't exist, it'll complain and exit.