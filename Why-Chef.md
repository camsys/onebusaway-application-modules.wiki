## Useful Links

* http://docs.opscode.com/chef_why.html
* https://learnchef.opscode.com/

## High level bullets:
* Chef is an infrastructure automation and configuration management framework
* Chef treats configuration/provisioning/deployments as more code
* Chef is opensource and completely free to use (though hosted variants exist at a fee)
* Chef uses Ruby as its configuration language
* Cambridge Systematics has been using Chef to deploy and upgrade onebusaway-nyc (and many other deployments) for many years now, with great success
 
### Why Chef for OneBusAway?
* to ease/automate service changes!
* Ask any person involved with OneBusAway how the entire project is configured
* Ask any person involved with OneBusAway:
** what the current configuration is
** what version of each component is running
** what components are deployed where
* Ask for a time estimate of setting up a new (staging) environment that mirrors production, but does not use any production resources

### Answering with Chef
* Simple (re-)deployments via centralizing configuration and deployment procedures, and automating those
* The code is the documentation:  recipes and roles represent the procedure for deploying, instead of notes/documentation that fall out of date
* By hosting on github, you have built-in tagging/version management for any point in time.  Branches can be added to support more advanced roll-outs
* A quick glance at an environment file describes critical configuration; URLs, versions, usernames and other credentials

### Low level thoughts:
* github would host a private repo containing OneBusAway specific configuration and passwords
* after pulling a specific version (master/branch) of the chef-repo, chef-solo would run the specified "role"
* "role" in these cases would be tds, api, webapp, admin, etc.  The purpose of a server configuration
* goal to support rackspace, aws, or simply bare-metal boot-strapping of dependencies and configuration
* enabling ssh and private key authentication allows for powerful remote deployments/upgrades