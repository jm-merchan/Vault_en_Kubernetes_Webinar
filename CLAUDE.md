# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A hands-on lab for running HashiCorp Vault Enterprise on Kubernetes (Minikube), delivered as Jupyter notebooks plus the helper scripts those notebooks call. There is no application to build and no CI: the "product" is the notebooks, their recorded outputs, and the evidence the scripts produce. Notebook prose and the README are in Spanish; scripts, code comments and `dr_test/` are in English. Keep each file in the language it already uses.

## The lab environment everything assumes

Notebooks and scripts are not self-contained; they share state created by `1_Deploy_Vault_minikube.ipynb`:

- Minikube profile and kubectl context `workshop-k8s`, Podman driver, on macOS.
- Vault Enterprise, 3-node Raft HA with TLS, Helm release `vault` in namespace `vault`. A logrotate sidecar (`config-map-logrotate.yaml`) shares the PID namespace so it can `pkill -HUP -x vault`.
- `/tmp/vault` (`WORKDIR`) holds the CA, unseal key, root token and `config.env` (`VAULT_ADDR`, `VAULT_TOKEN`, `VAULT_CACERT`). Notebook 1 deletes and recreates this directory.
- `VAULT_ADDR=https://127.0.0.1:8200` only works while the `kubectl port-forward pod/vault-0 8200:8200` cell from notebook 1 is running. In-cluster workloads use `https://vault.vault.svc.cluster.local:8200` instead, which spreads load over active and performance standbys.
- The Enterprise license is read from `vault.hclic` in the repo root (git-ignored).

Every notebook starts by loading `/tmp/vault/config.env` (`load_dotenv` in Python cells; `%%bash` cells inherit the environment). Scripts do the same:

```bash
set -a; source /tmp/vault/config.env; set +a
```

Notebooks have ordering dependencies (README "Secuencia recomendada"). The one that most often bites: `10_Transit.ipynb` needs `pki_int` from `2_PKI_API_EST.ipynb` to issue its TLS client certificate.

## Commands

All commands run from the repo root against the live lab. None of them are safe to point at a real Vault.

EST / SCEP validation (create isolated mounts per run, clean them up, write evidence under `evidence/`):

```bash
bash scripts/test_est_auth_matrix.sh                    # 41-request EST auth matrix
bash scripts/test_est_auth_matrix.sh --cert-lifecycle   # enroll + two re-enroll rounds only
bash scripts/test_scep_shared_credential.sh             # SCEP, shared challenge then cert auth
bash scripts/test_scep_shared_credential.sh --cert-only # SCEP with per-device certs from the first request
SCEP_TEST_CERT_AUTH=false bash scripts/test_scep_shared_credential.sh   # challenge baseline only
```

Each run permanently adds to Vault's client-count history even though it removes its resources, so do not rerun these casually. The `verify_*.jq` files are the assertions applied to the collected evidence.

Go helper (`scripts/scep-message`, builds/verifies RFC 8894 PKCS#7; curl does the HTTP):

```bash
cd scripts/scep-message && go test ./...
cd scripts/scep-message && go test -run TestHasChallenge ./...
```

The SCEP script builds it with `GOPROXY=off GOSUMDB=off`, i.e. only from modules already in the local cache.

Transit benchmark with telemetry (details in `vault-benchmark/telemetry/README.md` and `EXTERNAL_TCP.md`):

```bash
bash ./vault-benchmark/telemetry/start.sh                                        # Prometheus, exporters, socket receivers, port-forward on :19090
python3 ./vault-benchmark/telemetry/scenarios.py prepare --allow-suspend-audit   # saves and suspends existing audit devices
VBB_SUITE_ID=<id> python3 -u ./vault-benchmark/telemetry/suite.py                # full matrix; resumes pending cases for that id
bash ./vault-benchmark/run-observed.sh socket-default ./vault-benchmark/vb-transit-100.hcl batch-100   # one case
python3 ./vault-benchmark/telemetry/scenarios.py restore                         # always restore after single cases or an interruption
python3 ./vault-benchmark/telemetry/report.py <id>                               # rewrites notebook cells + runs/<id>-summary.md
python3 ./vault-benchmark/telemetry/verify_suite.py <id>
python3 ./vault-benchmark/telemetry/test_receiver.py                             # local, no cluster: socket receiver byte-for-byte + rotation
```

`run-vb.sh <hcl> <label>` runs the host binary through the port-forward (one pod); `run-vb-job.sh <hcl> <label>` runs the `vault-benchmark:demo` image as a Job against the Service. The image and the patched binary are built by cells in `10_Transit.ipynb`, cross-compiled for the Minikube node architecture.

DR replication test (`dr_test/`, self-contained; does not use the `vault` namespace or `/tmp/vault`):

```bash
./dr_test/replicate.sh up | test-start [secs] | watch [--errors|--all] | status | heal | test-stop | down [--delete-profile]
```

It creates real AWS resources (KMS key, IAM user/role) using admin keys from `vault_test_accessKeys.csv`, deploys primary `vault23` and DR `vault23dr`, and keeps tokens and AWS keys in `~/.vault-dr-test`. The header comment of `replicate.sh` records the findings that explain `status`' clock-skew output and why `heal` exists.

## Architecture notes that span files

**Notebooks with generated content.** Do not hand-edit these parts:

- `SCEP_Intune_Validation.ipynb` is generated in full by `scripts/build_scep_intune_notebook.py`; change the script and regenerate (`SCEP_NOTEBOOK_OUTPUT` overrides the destination).
- In `10_Transit.ipynb`, the benchmark result cells are located by cell metadata (`vbb_scenario` + `vbb_label`, `vbb_config_scenario`, `vbb_external`, `vbb_external_run_id`) and overwritten by `telemetry/report.py` and `external_report.py`. Preserve that metadata when editing nearby cells; edit the reporters to change what those cells say.

When editing any notebook, use a notebook-aware edit that keeps existing outputs: the recorded outputs are the lab's evidence, and several notebooks are hundreds of KB because of them.

**Benchmark layering** (`vault-benchmark/`):

- `gen-vb-hcl.py` generates the `vb-transit-<n>.hcl` fixtures (95/5 encrypt/decrypt request mix, batch encrypt, unit decrypt, HTTP/1.1, `use_existing_mount`). `vb-transit-9000.hcl` actually holds 8982 items. The run scripts derive items-per-request by counting `plaintext =` lines in the HCL.
- `telemetry/scenarios.py` owns audit state: seven scenarios (`none`, `file-*`, `socket-*` × default / no-request / combined) defined by audit device options plus the Transit mount's `audit_non_hmac_response_keys` tune. `prepare` stashes the original audit config in `/tmp/vault/vbb-observability/original.json`; recreating a device changes its HMAC key, which is why it requires an explicit flag.
- `telemetry/run.py` runs one case (validate → Job → collect PromQL → evidence directory under `vault-benchmark/runs/`); `suite.py` iterates the matrix; `verify_*.py` and `reconcile_audit_boundaries.py` cross-check audit log contents against benchmark counters.
- Three variants share that shape with their own setup/suite/report files: in-cluster UNIX socket (`setup.py`, `receiver.py`), UDP (`udp_*`), and a TCP receiver in a sibling Podman container outside Minikube (`external_*`, state in `/tmp/vault/vbb-tcp-external`).
- `telemetry/common.py` is the shared kubectl/Vault-API helper; it uses only the standard library, as does the rest of `telemetry/` and `dr_test/`.
- Results are not comparable to production: all three Vault pods, the load generator and Prometheus share 2 effective CPUs and one VM disk.

**Transit demo apps** (`transit-apps/`): a Python (`hvac`) and a Java (Spring Cloud Vault) client that log in with TLS cert auth and get 1-minute non-renewable batch tokens, so both must re-login rather than renew. Images are built inside Minikube (`minikube image build`, `imagePullPolicy: Never`) by a cell in `10_Transit.ipynb` and deployed with `transit-apps/k8s.yaml`.

**DR probes** (`dr_test/`): `probe_*.py` write through `kubectl exec` into the pods (helpers in `probe_common.py`), `monitor_logs.py` and `kms_watch.py` collect server-side and CloudTrail evidence, `watch.py` merges them into one host-clock timeline. `aws_env.py` creates and deletes the AWS side.

**Auto-unseal notebooks** (`Auto_unseal_AWS_*.ipynb`) are per-Vault-version variants of the same experiment (AssumeRole vs Web Identity/OIDC for `seal "awskms"`). They are deliberately not mentioned in the README.

## Things to know before committing

- `.gitignore` excludes `*json`, `*txt`, `*csv` and `*hclic` everywhere. Evidence (`evidence/`, `vault-benchmark/runs/`, `results-*.txt`), benchmark fixtures generated as JSON, and `requirements.txt` files are therefore never committed; a new file with one of those extensions will be silently ignored.
- The repo root holds live secrets that are ignored but present on disk: Vault license files (`*.hclic`) and AWS access keys (`vault_test_accessKeys.csv`). Notebook outputs can also capture tokens; GitHub Push Protection rejects such commits, so scrub outputs that print `VAULT_TOKEN`, unseal keys or AWS keys.
- `transit-apps/java/target/` build output is tracked; avoid adding more.
- The README links to `PKI_EST_SCEP_Validation_Report.md`, which is not in the repository.
