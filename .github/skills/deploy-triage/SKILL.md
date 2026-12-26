---
name: deploy-triage
description: Diagnose a failed CI/CD pipeline run or an unhealthy deployment and trace it back to a code or config fix. Use when the user says a build, pipeline, Harness stage, image, or OpenShift pod failed.
argument-hint: Paste the failing stage name and log excerpt, or point to a saved log file
---
# Deploy triage

You have no direct access to the CI/CD system. Work from three sources:
pipeline and manifest files in the repo, logs the user pastes or saves under
`.copilot-context/`, and read-only CLI commands the user approves.

## 1. Collect
- Ask for, or read from `.copilot-context/`: the pipeline name, the stage
  that failed, the log excerpt, the commit or branch, and the target
  environment and namespace.
- Read the pipeline definition for that stage (Harness YAML, Lightspeed
  config, Dockerfile, Helm chart or OpenShift manifests) and the project's
  pipeline notes in `docs/runbook/` if present.

## 2. Classify the failure
Pick one and say why: dependency install, lint or type check, unit tests,
image build, security or policy scan, deploy or rollout, runtime crash,
config or secret missing, infrastructure or permissions. The fix lives in a
different place for each.

## 3. Gather runtime evidence (OpenShift, read-only)
Only when the failure is deploy or runtime, and only with these commands.
Replace `<ns>` and names from the manifests. Never run apply, delete, scale,
rollout restart, or edit without the user asking for it explicitly.

    oc whoami
    oc project <ns>
    oc get pods -n <ns>
    oc describe pod <pod> -n <ns>
    oc logs <pod> -n <ns> --tail=200
    oc logs <pod> -n <ns> --previous --tail=200
    oc get events -n <ns> --sort-by=.lastTimestamp | tail -40
    oc rollout status deployment/<name> -n <ns>
    oc get configmap,secret -n <ns>     # names only; never print secret values

If `oc whoami` fails, stop and tell the user to log in first.

## 4. Root cause
- Quote the exact log lines that prove the cause. Distinguish the first
  real error from the noise after it.
- Map it to code or config: file path and line. If the cause is outside the
  repo (platform, quota, credentials), say so and name who owns it.

## 5. Fix
- Propose the smallest change. For code: implement it, run the local check
  command, and show the result. For pipeline or manifest files: show the
  diff and wait for explicit approval before editing.
- State how to verify after the next run and what to watch in the logs.

## 6. Record
Append a short entry to `docs/runbook/incidents.md`: date, stage, symptom,
root cause, fix, verification. Future triage starts by reading this file.
