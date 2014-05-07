### What we will cover

This page describes how Snoozl uses [Prizms](https://github.com/timrdf/prizms/wiki/Installing-Prizms).

### Prereqs

According to [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing-Prizms), we need these two before we get started:

* Our git repo: `https://github.com/timrdf/snoozl.git`
* Our datahub.io entry: (none)

### Bootstrap Prizms

Then, following the instructions at [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing-Prizms):

```
$ cd; bash < <(curl -sL http://purl.org/twc/install/prizms | grep -v "^#..bin/bash$")
```

### Review, Understand, and Set the Eight Configuration Parameters

Then, following the instructions at [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing-Prizms):

```
$ prizms/bin/install.sh --help

$ opt/prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --proj-user snoozl --repos https://github.com/timrdf/snoozl.git --upstream-ckan --our-base-uri http://ec2-54-193-113-202.us-west-1.compute.amazonaws.com --our-source-id us --our-datahub-id
```

## On the old VM

```
$ opt/prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --proj-user km-prod --repos https://github.com/timrdf/snoozl.git --upstream-ckan --our-base-uri http://ec2-174-129-201-93.compute-1.amazonaws.com --our-source-id us --our-datahub-id
```