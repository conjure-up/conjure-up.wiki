# Deploying non-interactively (headless mode)

This is to allow those who do not wish to go through the tutorial based approach of deployment and quickly have the solution up and running. Usually if you've gone through the tutorial approach a couple of times it is under the assumption that you've learned what you need to for the deployment.

# Usage

    $ conjure-up kubernetes to localhost

In order to initiate a headless mode you will need to supply the **to _cloud_** as arguments to conjure-up. This will make the assumption that you want to deploy the spell with all it's defaults to the localhost(LXD) provider.

# Other public clouds

In order to deploy to other public clouds such as AWS or Azure, credentials will need to be pre-defined inside of Juju before deployment can occur. To add credentials follow these instructions https://jujucharms.com/docs/devel/credentials.