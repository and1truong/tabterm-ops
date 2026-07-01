# tabterm-ops — design mockups

Interactive HTML mockups for the **ops** module (browser-based Kubernetes
cluster management for [tabterm](https://github.com/and1truong/tabterm),
modeled after Lens). Open any file directly in a browser — no build step.
Each is theme-aware (Light / Dark / System, top-right toggle) and uses
tabterm's own theme tokens so it reads as part of the app.

This is an **orphan branch** — mockups only, no module source.

## Files

- **`tabterm-ops-mockup.html`** — the full ops view.
  - Per-**context** primary tabs (one per kubeconfig context) + per-**namespace**
    secondary tabs.
  - Lens-style nav tree (Workloads, Config, Network, Storage, Helm, Access
    Control, Custom Resources) — **no top-level Pods**: pods are reached by
    drilling into a controller.
  - Deployments list → **controller detail** with scoped Pods, **Autoscaling
    (HPA)**, and **Config & Secrets** referenced by the pod template.
  - Pod detail drawer (Details / Logs / YAML / Events); Cluster overview
    dashboard (CPU / Memory / Pods + Issues).

- **`tabterm-ops-pod-access.html`** — side-by-side comparison of two ways to
  reach a Pod once Pods are removed from the top nav (drill-in vs. drill-in +
  searchable Pods). Variant A (drill-in) was chosen.

## Screenshots

- **`screenshots/4c9392.png`** — the full ops view mid-flow: a Deployment
  (`payments-api`) drilled in — showing Autoscaling (HPA over target) and
  Config & Secrets — with a scoped Pod selected and its detail drawer open.

  ![ops module — controller detail + pod drawer](screenshots/4c9392.png)
