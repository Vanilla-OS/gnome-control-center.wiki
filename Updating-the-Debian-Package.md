The build environment for GNOME is going to need specific versions of the related components in order for it to build correctly.  In the case of VanillaOS this should be pulling dependencies from the testing repository, `pico:dev`.  This can be done inside of a container, chroot, or similar mechanism.

### Install Build Dependencies
From that debian-based build environment:
```bash
sudo apt install -y git-buildpackage devscripts
```
### Pull from Upstream Debian
To pull the latest debian packaging, we will need to pull those changes from the debian repository.  From your local clone of the VanillaOS gnome-control-center repository:
```bash
git remote add salsa https://salsa.debian.org/gnome-team/gnome-control-center.git
git fetch --all
```
GBP requires that you check out specific branches locally that it uses to compare and build the package.  The two main branches are `upstream/latest` and `pristine-tar`.
## 
```bash
git checkout salsa/upstream/latest
git checkout salsa/pristine-tar
git checkout main
```
Now, you will need to merge the upstream debian packaging into the local `main` branch.
```bash
git merge debian/1%48.1-2 # replace this with the appropriate tag
```
>[!Important]
> You will have to resolve merge conflicts in the changelog.  When resolving conflicts, order the changes by the changelog dates.

### Apply Patches
To apply patches, import the patches into the patch queue and then export them.  This will attempt to apply the patches and if successful, create a new commit with the changes.
```bash
gbp pq import
gbp pq export
```
If the patches do not apply, you will have to manually resolve the issues.  They can fail to apply for a couple of reasons:
1. The patched change has been merged upstream.  Check where that patch is attempting to be applied and see if the changes already exist.  This happens when debian will pull changes early that haven't been accepted upstream.
2. Changes in the file that is attempting to be patched are causing the patch to not be able to apply cleanly.  This can be resolved by editing the patch in the patch queue to align with upstream.  (ie. editing patch line numbers or surrounding code that has changed.

Once the patches will apply cleanly, commit your changes.

### Update the Changelog
The debian changelog includes all the changes from Debian as well as Ubuntu.  Add a changelog entry for the new release
```bash
dch -i
```
```
gnome-control-center (1:48.1.1~99-orchid) unstable; urgency=medium

  * Merge debian/1%48.1-2

 -- Jarred Wilson <jarred.wilson12@gmail.com>  Thu, 22 May 2025 10:35:14 -0500
```
After adding a changelog entry, commit your change.

### Build the Debian Package
GBP will create the upstream tar, apply the patches, and build the debian package.
```bash
gbp buildpackage -S --git-debian-branch=main
```
### Update Github Actions
Currently, this is required due to the hardcoded version number in the Github Actions build and release pipelines.  Change the version in the relevant locations as shown:
```
wget https://github.com/vanilla-os/gnome-control-center/tarball/main
mv main ../gnome-control-center_48.1.1~99-orchid-stable.orig.tar.gz
dpkg-buildpackage -b -uc -us
tar cvf ../gnome-control-center.tar.xz ../*.deb
```
Commit those changes and push all of them to main.

### Create a Release
Create a new tag based on the new tip of the main branch.  You can do this by:
```bash
git tag <tag>
git push <remote> <tag>
```
The github actions pipeline will create a new release based on the tag that was pushed up.