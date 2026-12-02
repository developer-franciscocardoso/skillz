---
name: build-footprint
description: >-
  Shrink production artifacts and improve build speed using measured changes.
---

# Trace the shipped bytes

Build a release from the same lockfile and target platform. Measure download
bytes, unpacked bytes, clean build time, and incremental build time separately.
Inspect layers or package contents for the largest removable component.
Deleting a file in a later container layer can leave its bytes in the image.

Compare production-only dependencies, narrower build inputs, or a staged build
one change at a time. Exercise dynamic imports, TLS, migrations, and startup
where relevant from the final artifact in a clean environment. Keep licenses
and required diagnostics. Report the smallest passing artifact and any build
time or cold-start tradeoff.
