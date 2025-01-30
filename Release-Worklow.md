For illustration purposes, we will use the `v3.5.18` release of etcd.

## Launchpad Release Workflow

To release a new version of etcd to [Launchpad](https://git.launchpad.net/etcd/), follow these steps:
1. Clone etcd from GitHub: `git clone https://github.com/etcd-io/etcd.git`
2. Checkout the release tag: `git checkout v3.5.18`
3. Create a new branch with the same name as the Launchpad main branch: `git checkout -b lp-3.5`
4. Change remote origin to Launchpad: `git remote set-url origin git+ssh://skourta@git.launchpad.net/etcd`
5. Push the branch to Launchpad: `git push origin lp-3.5`
6. Create a new tag with the same name as the release tag: `git tag -a lp-v3.5.18 -m "Release v3.5.18"`
7. Push the tag to Launchpad: `git push origin lp-v3.5.18`

The release is now available on Launchpad.

## Snap Release Workflow

To update the snap package, follow these steps:
1. Clone the snap package from GitHub: `git clone git@github.com:canonical/charmed-etcd-snap.git`
2. Create a new branch for the release: `git checkout -b v3.5.18`
3. Update the `version` and `parts.etcd.source-tag` in the `snapcraft.yaml` file to `3.5.18`
4. Commit the changes: `git commit -m "Release v3.5.18"`
5. Push the branch to GitHub: `git push origin v3.5.18`
6. Create a pull request on GitHub and merge it.
