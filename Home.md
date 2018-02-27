# conjure-up

Conjure-up lets you summon up a big-software stack as a “spell” - a model of the stack, combined with extra know-how to get you from an installed stack to a fully usable one. Start using your big software instead of learning how to deploy it.

## Dev Tips

While developing you don't want to report errors to sentry. To disable put this in `~/.config/conjure-up.conf`

```
[REPORTING]
notrack = true
noreport = true
```

## Bugs against Juju

These are bugs reported against Juju that are affecting this project:

https://bugs.launchpad.net/juju/+bugs?field.tag=conjure