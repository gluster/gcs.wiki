* Repos that need to cut a release
  * Glusterfs (Do we build on top of Gluster-5 tag or HEAD of release-5 branch?)
  * Glusterd2 (Is there a tag or master?)
  * gluster-csi-driver
  * Gluster-block (What’s the plan here?)
  * Anthill
  * Gluster-prometheus (Going forward)
* Branch for release & edit image tags to lock down versions
* Run regression on chosen artifacts (when we have it)
* Tag release version
* Prepare release notes
  * Contents (Where do we get this info?)
  * Major new features
  * Fixes
  * Known issues
* Send out announce
* Blog post (copy of announcement)

Locking down container images:
* Images to lock down (currently) are:
  * gluster-csi-driver - deploy/templates/gcs-manifests/gcs-csi.yml.j2
  * glusterd2-nightly - deploy/templates/gcs-manifests/gcs-gd2.yml.j2
* Other images that are already version locked (no action required):
  * Kubernetes csi containers
  * etcd operator
* How to lock down:
  * Master uses “latest”, so we need to locate the image sha for that…
  * With docker:
    * `docker pull image:tag`
    * `docker inspect image:tag`
    * SHA is available at: .ContainerConfig.Image
  * With skopeo:
    * `skopeo inspect docker://<image>:<tag>`
    * SHA is available at .Digest
  * Perform lockdown:
    * Replace `image: <image>:<tag>` with `image: <image>@sha256:<hash>`