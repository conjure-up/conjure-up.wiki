In addition to deploying single bundles directly, **conjure-up** has a notion of searching by keywords to display multiple bundles during a deployment.

In order to get your bundle listed in during `conjure-up` it needs to contain specific tags in the **bundle.yaml** along with being promulgated to the **recommended** section of the charmstore.

In order for a description of the bundle to be displayed in the UI the **bundle.yaml** format allows the use of a **description** tag which conjure-up will use.

For example if you want your bundle to be seen when someone types `conjure-up kubernetes` you would add this to bundle.yaml file:


```yaml
description: |
  Kubernetes clustering with logging
tags:
  - conjure-kubernetes
```

Once this bundle is promulgated (blessed) it will then show up in the list of variants(bundles) to deploy in `conjure-up`