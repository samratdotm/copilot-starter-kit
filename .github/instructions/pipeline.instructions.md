---
name: Pipeline and deployment context
description: What our CI/CD and runtime look like, for build and deploy work
applyTo: '**/*.yaml,**/*.yml,**/Dockerfile*,**/helm/**,**/openshift/**,**/.harness/**'
---
# CI/CD and runtime (fill in, then keep current)

- Source control: <GitHub Enterprise org/repo>. Default branch: <main>.
- CI: Harness pipeline `<name>` in project `<project>`. Triggered on <push to
  branch / PR>. Stages in order: <install> -> <lint+types> -> <tests> ->
  <image build> -> <scan> -> <deploy to dev>.
- Lightspeed: <what it does in our flow, e.g. image promotion / policy gates>.
- Runtime: OpenShift cluster `<cluster>`, namespaces: dev `<ns>`, uat `<ns>`,
  prod `<ns>`. Workloads: <deployment names>. Config via ConfigMap `<name>`,
  secrets via `<vault / sealed secret>`.
- Logs and dashboards: <Splunk / Kibana / Grafana URLs or names>.
- Where pipeline files live in this repo: <paths>.
- Common failures seen so far: see docs/runbook/incidents.md.

Rules
- Never print secret values. Reference them by name.
- Never run write commands against any cluster without an explicit request.
- Prod changes go through the pipeline only; no manual oc changes.
