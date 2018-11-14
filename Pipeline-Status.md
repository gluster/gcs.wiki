## Glusterfs: YELLOW
* Build pipeline exists; test pipeline is weak
* Want glusto-based that tests GCS features specifically
* Nigel will work with QE to get the tests sorted.

## Glusterd2: GREEN
* All CI work is in a good state.

## Gluster-block: RED
* Has a pre-commit build step now, but only works with Centos7/F27.
* Depends on other projects in order to build
* No tests to speak of (only 1 test file)
* AI: Nigel will work with Amar to get this sorted.

## CSI-Driver: GREEN
* Build automation complete!
* All patches are tested before being merged as well.

## Operator: RED
* No code at this point
* No real plan here.
* Project needs to get w/ Nigel re what this will look like
* AI: John will document a plan.

## Gluster-prometheus: YELLOW
* gluster-prometheus has RPMs now.
* Builds into the container by default.
* Test situation is unknown. Needs some automated testing.