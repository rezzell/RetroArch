# Maintaining the RetroArch fork

Keep master aligned with libretro/master. Run fork-maintenance from
integration/latest. On a fresh clone, fetch fork-maintenance/bootstrap
and use its .agents/patch-stack.yaml if the checkout lacks a manifest.
Maintain the manifest on that bootstrap branch so it survives rebuilds.

## Patch order

1. Base feat/enable-s3-platforms directly on master. Submit S3 changes
   to libretro from this branch.
2. Base chore/workflow-dispatch-build-refs independently on master so
   manual dispatch can be reviewed in its own upstream PR.
3. Apply chore/fork-ci after dispatch. Keep runner selection, artifact
   packaging and fork-specific triggers here.
4. Keep these notes on docs/fork-maintenance.

The manifest controls application order. Git ancestry controls what appears
in an upstream PR. Before submitting, fetch upstream and inspect
`git diff --stat upstream/master...feat/enable-s3-platforms` and
`git log --oneline upstream/master..feat/enable-s3-platforms`.
Both should show only product work.

Rebuild integration/latest from the synced master and the ordered patches.
Test the combined build there. Make fixes on the owning feature branch
and rebuild. Never use integration/latest as the upstream PR head.

## Device builds

Push integration/latest to run the hosted 3DS, Switch, Android, Windows
and Linux builds when their path filters match. Download the artifacts
from each workflow run. The Linux tarball preserves executable permissions
and requires compatible system libraries.

For an ARC build, select integration/latest in the CI Android manual
workflow. Alongside Android it calls 3DS, Switch and Linux with the
organization runner chooser and an Ubuntu fallback. The clean master
branch exposes Android dispatch. Dispatch changes present only on patch
branches do not add buttons to master.
