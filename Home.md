# Welcome to the MyInfra Repo:

The Azure infra is created by Azure bicep and automated using GitHub Actions.

### brances:
3 brances are used to provision the infra in different environments.

### Environments:
In this two environments are used.
1. dev
2. qa

### Release conditions:
1. Approval is needed to deploy 
2. branch rules
   * master branch to dev (other than master deployment will fail)
   * master/release to qa




