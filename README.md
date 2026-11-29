# VorPilot charts

The Helm chart repository of [VorPilot](https://github.com/vortilis/vorpilot).

```bash
helm repo add vorpilot https://vortilis.github.io/charts
helm repo update vorpilot
helm search repo vorpilot --versions
```

The index lists the charts' packages, which are files of each release. Every
chart is also published, signed, in the OCI registry `oci://ghcr.io/vortilis/charts`.
The index is written by the release workflows; do not edit it by hand.
