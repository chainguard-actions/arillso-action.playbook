<!-- markdownlint-disable -->

# Hardening Report: arillso--action.playbook/0.5.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **arillso--action.playbook/0.5.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a version tag instead of a SHA digest: `image: "docker://ghcr.io/arillso/action.playbook:0.5.0"`. A tag can be moved to point at a different image, so this is open to a supply-chain attack. Pin it to the digest instead: `docker://ghcr.io/arillso/action.playbook@sha256:<digest> # 0.5.0`.

Locations:

- `action.yml:214`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index dcfa3db..6787cde 100644
--- a/action.yml
+++ b/action.yml
@@ -205,7 +205,7 @@ outputs:
 
 runs:
     using: "docker"
-    image: "docker://ghcr.io/arillso/action.playbook:0.5.0"
+    image: "docker://ghcr.io/arillso/action.playbook:0.5.0@sha256:894c1d5740ba46d90d14fd9efa7c896bebcc4baaf4c96e34f8165d7a1812faf5"
 branding:
     icon: "play-circle"
     color: "black"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/arillso/action.playbook:0.5.0@sha256:894c1d5740ba46d90d14fd9efa7c896bebcc4baaf4c96e34f8165d7a1812faf5. The digest came from a registry lookup and matches the one the previous harden used. The docker:// scheme and the tag are kept in the reference, so the runner still pulls the image instead of treating it as a local Dockerfile path.

