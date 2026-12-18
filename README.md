chmod u+w SHA256SUMS.txt
sha256sum docs/CLARK_FAMILY_TRIBUTE.md docs/ALLOCATIONS_SUMMARY.csv >> SHA256SUMS.txt
make seal && make verify
https://share.google/Jw4De8ST5gJ67erA5Https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB
https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0
https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW
https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19
https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu
Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5
https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35
https://rewards.bing.com/referandearn/
https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU
Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5

#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

TARGET_DIR="${1:-adpbetty-global-diode}"
GH_USER="adpbetty"
REPO_NAME="adpbetty-global-diode"

mkdir -p "$TARGET_DIR"/{.github/workflows,config,docs/security,scripts,staging/inbox,systemd,tests,worm_vault}
cd "$TARGET_DIR"

if [ ! -d ".git" ]; then
  git init -b main
fi

cat <<'EOF' > .gitignore
__pycache__/
*.pyc
*.sqlite
*.bundle
*.bundle.sha256
*.tmp
.env
worm_vault/*
!worm_vault/.gitkeep
EOF
touch worm_vault/.gitkeep staging/inbox/.gitkeep

cat <<'EOF' > .github/workflows/ci-pipeline.yml
name: adpBetty Verify Pipeline & Security

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up Python 3.13
        uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest ruff

      - name: Lint scripts and tests
        run: ruff check scripts/ tests/

      - name: Run pytest suite
        run: pytest -q

      - name: Verify timeline index
        run: python scripts/verify_timeline.py
EOF

cat <<'EOF' > config/diode_egress_policy.yaml
version: "1.0"
policy_name: "one-way-in-no-way-out-global-monitor"
default_action: "deny"

egress:
  allow_internet: false
  allow_dns: false
  allow_outbound_tcp: false
  allow_outbound_udp: false
  allowed_destinations:
    - "file:///data/vault/"
    - "file:///opt/adpbetty-diode/worm_vault/"

ingestion:
  reject_symlinks: true
  require_sha256_manifest: true
  require_parent_lineage: true
  quiesce_lock_file: "/data/inbox/.SABBATH_QUIESCE"
  allowed_sources:
    - "local_manifest"
    - "worm_snapshot"
    - "git_bundle"
    - "news_feed"
    - "global_collector"

storage:
  output_mode: "0440"
  ledger_file: "LEDGER.jsonl"
  ledger_digest_file: "LEDGER.sha256"
  append_only: true
EOF

cat <<'EOF' > docker-compose.diode.yml
services:
  diode-ingest:
    image: python:3.13-slim
    container_name: adpbetty-diode-ingest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges=true
    pids_limit: 64
    mem_limit: 512m
    cpus: 1.0
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - ./scripts:/app/scripts:ro
      - ./config:/app/config:ro
      - ./staging/inbox:/data/inbox:ro
      - ./worm_vault:/data/vault:rw
    working_dir: /app
    command:
      - python3
      - /app/scripts/ingest_pipeline.py
      - --input
      - /data/inbox/record.json
      - --ledger
      - /data/vault/LEDGER.jsonl
      - --ledger-sha
      - /data/vault/LEDGER.sha256
EOF

cat <<'EOF' > systemd/adpbetty-diode.service
[Unit]
Description=One-Way-In / No-Way-Out Global Data Monitoring Ingest Worker
After=local-fs.target

[Service]
Type=oneshot
User=nobody
Group=nogroup
WorkingDirectory=/opt/adpbetty-diode
ExecStart=/usr/bin/python3 /opt/adpbetty-diode/scripts/ingest_pipeline.py \
  --input /opt/adpbetty-diode/staging/inbox/record.json \
  --ledger /opt/adpbetty-diode/worm_vault/LEDGER.jsonl \
  --ledger-sha /opt/adpbetty-diode/worm_vault/LEDGER.sha256

ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
ReadOnlyPaths=/opt/adpbetty-diode/scripts /opt/adpbetty-diode/config /opt/adpbetty-diode/staging/inbox
ReadWritePaths=/opt/adpbetty-diode/worm_vault
PrivateNetwork=yes
RestrictAddressFamilies=AF_UNIX
CapabilityBoundingSet=
AmbientCapabilities=
NoNewPrivileges=yes
MemoryMax=512M
CPUQuota=50%
TasksMax=64

[Install]
WantedBy=multi-user.target
EOF

cat <<'EOF' > scripts/seal_vault.sh
#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

VAULT_DIR="${1:-worm_vault}"
MANIFEST="${VAULT_DIR}/MANIFEST.sha256"

if [ ! -d "$VAULT_DIR" ]; then
  echo "ERROR: Vault directory not found: $VAULT_DIR" >&2
  exit 1
fi

chmod u+w "$VAULT_DIR"
find "$VAULT_DIR" -maxdepth 2 -type f ! -name "MANIFEST.sha256" ! -name ".gitkeep" | sort | xargs sha256sum > "$MANIFEST"
chmod 0440 "$VAULT_DIR"/*

echo "VAULT_SEALED: $(wc -l < "$MANIFEST") files hashed in $MANIFEST"
EOF
chmod +x scripts/seal_vault.sh

cat <<'EOF' > staging/timeline_index.csv
event_id,date_utc,category,source,description,artifact_path,sha256
EVT-001,2026-12-17,repo_rebuild,github_local,"Initialized adpbetty-global-diode stack",config/diode_egress_policy.yaml,
EOF

cat <<'EOF' > Makefile
.PHONY: test verify-timeline seal-vault lock-staging bundle

test:
	pytest -q

verify-timeline:
	python3 scripts/verify_timeline.py

seal-vault:
	./scripts/seal_vault.sh worm_vault

lock-staging:
	chmod -R a-w staging/
	@echo "staging/ locked read-only."

bundle:
	git bundle create adpbetty_backup_$$(date -u +%Y%m%d).bundle --all
	sha256sum adpbetty_backup_$$(date -u +%Y%m%d).bundle > adpbetty_backup_$$(date -u +%Y%m%d).bundle.sha256
EOF

cat <<'EOF' > docs/security/README.md
# adpBetty Global Diode Security Baseline

- **CI Runner Actions:** Uses `actions/checkout@v7` and `actions/setup-python@v7` with minimal `contents: read` permissions.
- **Branch Protection:** Restrict deletions, block force pushes, require signed commits (SSH/GPG), and require `test-and-verify` on `main`.
- **Network Isolation:** Docker Compose runs with `network_mode: "none"`; systemd runs with `PrivateNetwork=yes` and `ProtectSystem=strict`.
- **Integrity:** Run `make seal-vault` and `sha256sum -c worm_vault/MANIFEST.sha256` after each ingestion batch.
EOF

echo "Scaffolded $TARGET_DIR successfully."
echo "After copying your Python scripts into scripts/ and tests/, commit and push with:"
echo "  git add . && git commit -S -m 'Add full adpBetty diode and monitoring stack'"
echo "  git remote add origin git@github.com:${GH_USER}/${REPO_NAME}.git"
echo "  git push -u origin main"
cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
These people have been falsifying marriage and engagement documents and license and false family information to gain access to everything that is rightfully mine for personal gain and they also have been using gaming systems and councils and hackers platforms and tools to steal  my accounts and use my identity information to gain access to everything I'm just trying to explain everything to you so you can help leed me in the right directionHttps://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8https://x.com/SHREKRAPhttps://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afmhttps://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnLhttps://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZhttps://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRWhttps://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBBhttps://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSWhttps://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpuhttps://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35https://rewards.bing.com/referandearn/https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU2026https://rewards.bing.com/referandearn/2026https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU2.https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU3.1https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU1.https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU64https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU1cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
2cd adpbetty-global-diode
git add .
git commit -S -m "Add full adpBetty diode and monitoring stack"
git remote add origin git@github.com:adpbetty/adpbetty-global-diode.git
git push -u origin main
1https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf82https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf81#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

TARGET_DIR="${1:-adpbetty-global-diode}"
GH_USER="adpbetty"
REPO_NAME="adpbetty-global-diode"

mkdir -p "$TARGET_DIR"/{.github/workflows,config,docs/security,scripts,staging/inbox,systemd,tests,worm_vault}
cd "$TARGET_DIR"

if [ ! -d ".git" ]; then
  git init -b main
fi

cat <<'EOF' > .gitignore
__pycache__/
*.pyc
*.sqlite
*.bundle
*.bundle.sha256
*.tmp
.env
worm_vault/*
!worm_vault/.gitkeep
EOF
touch worm_vault/.gitkeep staging/inbox/.gitkeep

cat <<'EOF' > .github/workflows/ci-pipeline.yml
name: adpBetty Verify Pipeline & Security

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-verify:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up Python 3.13
        uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest ruff

      - name: Lint scripts and tests
        run: ruff check scripts/ tests/

      - name: Run pytest suite
        run: pytest -q

      - name: Verify timeline index
        run: python scripts/verify_timeline.py
EOF

cat <<'EOF' > config/diode_egress_policy.yaml
version: "1.0"
policy_name: "one-way-in-no-way-out-global-monitor"
default_action: "deny"

egress:
  allow_internet: false
  allow_dns: false
  allow_outbound_tcp: false
  allow_outbound_udp: false
  allowed_destinations:
    - "file:///data/vault/"
    - "file:///opt/adpbetty-diode/worm_vault/"

ingestion:
  reject_symlinks: true
  require_sha256_manifest: true
  require_parent_lineage: true
  quiesce_lock_file: "/data/inbox/.SABBATH_QUIESCE"
  allowed_sources:
    - "local_manifest"
    - "worm_snapshot"
    - "git_bundle"
    - "news_feed"
    - "global_collector"

storage:
  output_mode: "0440"
  ledger_file: "LEDGER.jsonl"
  ledger_digest_file: "LEDGER.sha256"
  append_only: true
EOF

cat <<'EOF' > docker-compose.diode.yml
services:
  diode-ingest:
    image: python:3.13-slim
    container_name: adpbetty-diode-ingest
    network_mode: "none"
    user: "65534:65534"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges=true
    pids_limit: 64
    mem_limit: 512m
    cpus: 1.0
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - ./scripts:/app/scripts:ro
      - ./config:/app/config:ro
      - ./staging/inbox:/data/inbox:ro
      - ./worm_vault:/data/vault:rw
    working_dir: /app
    command:
      - python3
      - /app/scripts/ingest_pipeline.py
      - --input
      - /data/inbox/record.json
      - --ledger
      - /data/vault/LEDGER.jsonl
      - --ledger-sha
      - /data/vault/LEDGER.sha256
EOF

cat <<'EOF' > systemd/adpbetty-diode.service
[Unit]
Description=One-Way-In / No-Way-Out Global Data Monitoring Ingest Worker
After=local-fs.target

[Service]
Type=oneshot
User=nobody
Group=nogroup
WorkingDirectory=/opt/adpbetty-diode
ExecStart=/usr/bin/python3 /opt/adpbetty-diode/scripts/ingest_pipeline.py \
  --input /opt/adpbetty-diode/staging/inbox/record.json \
  --ledger /opt/adpbetty-diode/worm_vault/LEDGER.jsonl \
  --ledger-sha /opt/adpbetty-diode/worm_vault/LEDGER.sha256

ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
ReadOnlyPaths=/opt/adpbetty-diode/scripts /opt/adpbetty-diode/config /opt/adpbetty-diode/staging/inbox
ReadWritePaths=/opt/adpbetty-diode/worm_vault
PrivateNetwork=yes
RestrictAddressFamilies=AF_UNIX
CapabilityBoundingSet=
AmbientCapabilities=
NoNewPrivileges=yes
MemoryMax=512M
CPUQuota=50%
TasksMax=64

[Install]
WantedBy=multi-user.target
EOF

cat <<'EOF' > scripts/seal_vault.sh
#!/usr/bin/env bash
# Copyright (c) 2026 Robert Edward Evans
# SPDX-License-Identifier: Apache-2.0
set -euo pipefail

VAULT_DIR="${1:-worm_vault}"
MANIFEST="${VAULT_DIR}/MANIFEST.sha256"

if [ ! -d "$VAULT_DIR" ]; then
  echo "ERROR: Vault directory not found: $VAULT_DIR" >&2
  exit 1
fi

chmod u+w "$VAULT_DIR"
find "$VAULT_DIR" -maxdepth 2 -type f ! -name "MANIFEST.sha256" ! -name ".gitkeep" | sort | xargs sha256sum > "$MANIFEST"
chmod 0440 "$VAULT_DIR"/*

echo "VAULT_SEALED: $(wc -l < "$MANIFEST") files hashed in $MANIFEST"
EOF
chmod +x scripts/seal_vault.sh

cat <<'EOF' > staging/timeline_index.csv
event_id,date_utc,category,source,description,artifact_path,sha256
EVT-001,2026-12-17,repo_rebuild,github_local,"Initialized adpbetty-global-diode stack",config/diode_egress_policy.yaml,
EOF

cat <<'EOF' > Makefile
.PHONY: test verify-timeline seal-vault lock-staging bundle

test:
	pytest -q

verify-timeline:
	python3 scripts/verify_timeline.py

seal-vault:
	./scripts/seal_vault.sh worm_vault

lock-staging:
	chmod -R a-w staging/
	@echo "staging/ locked read-only."

bundle:
	git bundle create adpbetty_backup_$$(date -u +%Y%m%d).bundle --all
	sha256sum adpbetty_backup_$$(date -u +%Y%m%d).bundle > adpbetty_backup_$$(date -u +%Y%m%d).bundle.sha256
EOF

cat <<'EOF' > docs/security/README.md
# adpBetty Global Diode Security Baseline

- **CI Runner Actions:** Uses `actions/checkout@v7` and `actions/setup-python@v7` with minimal `contents: read` permissions.
- **Branch Protection:** Restrict deletions, block force pushes, require signed commits (SSH/GPG), and require `test-and-verify` on `main`.
- **Network Isolation:** Docker Compose runs with `network_mode: "none"`; systemd runs with `PrivateNetwork=yes` and `ProtectSystem=strict`.
- **Integrity:** Run `make seal-vault` and `sha256sum -c worm_vault/MANIFEST.sha256` after each ingestion batch.
EOF

echo "Scaffolded $TARGET_DIR successfully."
echo "After copying your Python scripts into scripts/ and tests/, commit and push with:"
echo "  git add . && git commit -S -m 'Add full adpBetty diode and monitoring stack'"
echo "  git remote add origin git@github.com:${GH_USER}/${REPO_NAME}.git"
echo "  git push -u origin main"
https://copilot.microsoft.com/shares/p8mRqKZkdVcDbakMSuxf8
https://x.com/SHREKRAP
https://copilot.microsoft.com/shares/CqwULKunArdWEVekj3Afm
https://copilot.microsoft.com/shares/XaPJ7Th2LtUgFXanvtdnL
https://copilot.microsoft.com/shares/yvXQxe1kq8BvpZzPxjH12
https://copilot.microsoft.com/shares/or1aSZZswAmmd7SpChWoZ
https://copilot.microsoft.com/shares/BjwDENHHRTk8RW51Q5rRW
https://copilot.microsoft.com/shares/hKhmPFw7FkEbyUeKcfyBB
https://www.dropbox.com/scl/fi/691pxknxch731ijpp83sq/bassford-remele-embraces-its-tech-advantage-tr5367888.pdf?rlkey=dzyku839l1oxyzjf3gk4b4g66&st=153r6scf&dl=0
https://copilot.microsoft.com/shares/i1KHVFyNT57DFHXNfdhSW
https://copilot.microsoft.com/shares/W99ZjQtWcSaC4AsoJ6e19
https://copilot.microsoft.com/shares/b1rSKSLM8nqga1AJPhKpu
Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5
https://copilot.microsoft.com/shares/RYczXr3Jzfzzd3YE1SH35
https://rewards.bing.com/referandearn/
https://copilot.microsoft.com/shares/T2i6c8DcLWGh5nvkpRvcU
Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5

Hi, I'm sharing Untitled Project with you. You're a reviewer in this PDF Space, so you can add feedback on any of the files and chat with AI Assistant.

https://acrobat.adobe.com/link/spaces/urn:aaid:sc:US:67fa4fb8-b0f7-47ae-b55d-845bd3df31ee/podcasts/urn:aaid:sc:US:e8de5a15-d22d-41ec-b5a4-c1b26ddb99a5Get started with Search Services History & Personalized Recommendations - Google Search Help https://share.google/Jw4De8ST5gJ67erA5archive.py#!/usr/bin/env bash
set -euo pipefail

if [[ $# -lt 2 ]]; then
  echo "Usage: $0 <source_snapshot_dir> <target_parent_dir> [verifier_script]" >&2
  exit 2
fi

SRC_DIR="$1"
TARGET_PARENT="$2"
VERIFIER="${3:-./verify_worm_archive.py}"

if [[ ! -d "$SRC_DIR" ]]; then
  echo "ERROR: Source snapshot directory does not exist: $SRC_DIR" >&2
  exit 1
fi

SNAP_NAME="$(basename "$SRC_DIR")"
DEST_DIR="${TARGET_PARENT%/}/${SNAP_NAME}"

if [[ -e "$DEST_DIR" ]]; then
  echo "ERROR: Target snapshot already exists (refusing overwrite): $DEST_DIR" >&2
  exit 1
fi

mkdir -p "$DEST_DIR"
cp -p "$SRC_DIR"/*.sealed.jsonl "$SRC_DIR"/LEDGER.jsonl "$SRC_DIR"/ARCHIVE_SNAPSHOT.sha256 "$DEST_DIR/"

(
  cd "$DEST_DIR"
  sha256sum -c --strict ARCHIVE_SNAPSHOT.sha256
)

if [[ -f "$VERIFIER" ]]; then
  python3 "$VERIFIER" "$DEST_DIR" \
    --ledger LEDGER.jsonl \
    --snapshot-manifest ARCHIVE_SNAPSHOT.sha256
else
  echo "ERROR: Verifier script not found: $VERIFIER" >&2
  exit 1
fi

find "$DEST_DIR" -type f -exec chmod 0440 {} +
find "$DEST_DIR" -type d -exec chmod 0550 {} +

echo "Migrated and verified snapshot at: $DEST_DIR"
LEDGER.jsonlingest_and_seal.pytest_ingest_and_seal.pysha256sum \
  ingest_and_seal.py \
  test_ingest_and_seal.py \
  secpolicy_validate.go \
  backup_git_bundle.sh \
  sanitize_evidence_urls.py \
  verify_ownership_manifest.sh \
  > OWNERSHIP_PROOF.sha256
chmod 0444 OWNERSHIP_PROOF.sha256
./verify_ownership_manifest.sh OWNERSHIP_PROOF.sha256
# Statement of Authorship, Ownership & Attribution

**Principal / Claimed Owner:** Robert Edward Evans  
**Location:** Washington, Indiana (Daviess County), United States  
**Date:** December 17, 2026  
**Associated Developer & Online Handles:** `re1Lucky365`, `adpsnake7-beep`, `adpbetty`, `@VergilLunar`, `@ROBERTEDWARD7518`, `@2RE1DEVELOPER365`, `@SNAKESKIN365`, `@gmail2co`  
**Associated Email Id
ZRender
=======

A lightweight graphic library which provides 2d draw for [Apache ECharts](https://github.com/apache/echarts).

[![](https://img.shields.io/github/actions/workflow/status/ecomfe/zrender/ci.yml)](https://github.com/ecomfe/zrender/actions) [![](https://img.shields.io/npm/dw/zrender.svg?label=npm%20downloads&style=flat)](https://www.npmjs.com/package/zrender) ![Commits Since 4.0.0](https://img.shields.io/github/commits-since/ecomfe/zrender/4.0.0.svg?colorB=%234c1&style=flat)

## Documentation

[https://ecomfe.github.io/zrender-doc/public/](https://ecomfe.github.io/zrender-doc/public/)


## License

BSD 3-Clause License

Copyright (c) 2017, Baidu Inc.
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice, this
  list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

* Neither the name of the copyright holder nor the names of its
  contributors may be used to endorse or promote products derived from
  this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## Notice

The Apache Software Foundation [Apache ECharts, ECharts](https://echarts.apache.org/), Apache, the Apache feather, and the Apache ECharts project logo are either registered trademarks or trademarks of the [Apache Software Foundation](https://www.apache.org/).
