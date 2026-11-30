# Yplay Custom Execution Environment

Execution environment which enables the execution of the playbooks in our repositories.

Install the pinned build tool and authenticate Docker to GHCR first:

```bash
python3 -m pip install -r requirements-build.txt
docker login ghcr.io
```

Build and publish an immutable image tag matching the source commit:

```bash
TAG=$(git rev-parse --short HEAD)
IMAGE="ghcr.io/blue-networks/yplay-custom-ee:${TAG}"
ansible-builder build --container-runtime docker -t "$IMAGE"
docker push "$IMAGE"
```

After publishing, update the AWX Execution Environment image to the new tag. The
Yplay Customer Reconcile v2 templates use the registered Yplay EE, which is
currently pinned to a commit-specific image tag.

## Collection-only nokia.isam 1.3.1

This branch pins the published Nokia collection release **1.3.1** (tag `1.3.1`,
commit `1b07910868260e26e07b28261d5ab1a537c9f767`): 1.2.2 plus write verification after a write (`verification: {verified,
remaining_commands}`, 1.3.0), cliconf capabilities without device commands, the
`isam_ethernet_onts` admin-state default fix and a warning for outdated full entries on
`deleted` (1.3.1). `requirements.yml` pins the release tag for subsequent full rebuilds.

`Dockerfile.collection-release` retains the tested runtime digest from tag
`628f43b` and replaces only the Nokia collection. Other Python packages,
collections and the SSH stack are not upgraded. The previous EE sources remain
available at commits `cd80956` (nokia.isam 1.2.2), `b47cf1a` (1.2.1, not rolled out), `3924bf2` (1.2.0), `254e446` (1.1.0), `71cc825` (1.0.1),
`1369a5b` (1.0.0) and `9005bca` (0.3.13).

Use the release assets as the build context: the archive and its checksum, as
published, and nothing else (no inventories, credentials, private captures or a
project checkout).

```sh
BUILD_CONTEXT=$(mktemp -d)
gh release download 1.3.1 -R jahknem/nokia.isam -D "$BUILD_CONTEXT"
(cd "$BUILD_CONTEXT" && sha256sum --check nokia-isam-1.3.1.tar.gz.sha256)
IMAGE="ghcr.io/blue-networks/yplay-custom-ee:$(git rev-parse --short HEAD)"
docker build --network none -f Dockerfile.collection-release \
  -t "$IMAGE" "$BUILD_CONTEXT"
```

The Docker build checks the archive's checksum before installation and labels the
image with the collection version and source revision. Verify the installed
collection and run offline module smoke tests before any rollout. For a local
non-root smoke test, use a writable temporary home rather than inherited root-owned
Ansible build caches:

```sh
docker run --rm --network none --tmpfs /tmp:rw,mode=1777 -e HOME=/tmp \
  --entrypoint ansible-galaxy "$IMAGE" collection list nokia.isam
```

Building the image does not publish it or update AWX/NOC. Pushing and deployment
require a separate decision and review of the collection's 1.0 upgrade notes
(CHANGELOG, "Upgrade and validation boundary"). Do not overwrite an existing image tag or assume the major schema changes
are safe for unchanged playbooks.

### Offline validation of nokia.isam 1.3.1 (2026-11-30)

As for 1.2.1 below, against `cd80956`: Python packages identical, nokia.isam the only
collection that differs (1.2.2 to 1.3.1), labels version 1.3.1 and revision `1b079108`,
723 installed files match `FILES.json`, all documentation loads. With the installed
collection: read-only on one MSAN the context read and further reads succeed (30 small
reads 0.20 s each, identical replies); on the lab ISAM a VLAN create and delete both report
`verification.verified: true`, a repeat changes nothing, configuration restored. Local
image validation, not an AWX rollout.

### Offline validation of nokia.isam 1.2.2 (2026-11-30)

As for 1.2.1 below, against `b47cf1a`: Python packages identical, nokia.isam the only
collection that differs (1.2.1 to 1.2.2), labels version 1.2.2 and revision `e6f43387`,
722 installed files match `FILES.json`, all documentation loads. Read-only on one MSAN
with the installed collection: the context read that failed with 1.2.1
(`show pon interface`, 30 s command timeout) and three further reads succeed; 30 small
reads at 0.17 s each with identical replies. Local image validation, not an AWX rollout.

### Offline validation of nokia.isam 1.2.1 (2026-11-30)

Built locally from the downloaded release assets (checksum verified) with networking
disabled, and run as UID 1000 without network, host inventory or credential mounts: Python
packages identical to `3924bf2`, nokia.isam the only collection that differs (1.2.0 to
1.2.1), the image labels carry version 1.2.1 and revision `de2e7a1f`, all 722 installed
collection files match the archive's `FILES.json` checksums, all 78 module documentation
entries, the connection documentation and the cliconf documentation (with
`isam_exact_prompt_reads`) load. The collection imports with the bundled netcommon 8.2.0
outside Ansible's plugin loader. Ansible Core stays 2.19.12. This records local image
validation only, not a registry push or AWX rollout.

### Offline validation of nokia.isam 1.2.0 (2026-11-30)

Built locally from the downloaded release assets (checksum verified) with networking
disabled, and run as UID 1000 without network, host inventory or credential mounts:
`ansible-galaxy collection list` shows nokia.isam 1.2.0 and ansible.netcommon 8.6.1,
the image labels carry version 1.2.0 and revision `c42acb45`, all 722 installed
collection files match the archive's `FILES.json` checksums, and all 78 module
documentation entries and the connection documentation load. An offline playbook parsed
`isam_interfaces` and refused `user` on a PON port, as the release expects. Ansible Core
stays 2.19.12. This records local image validation only, not a registry push or AWX
rollout.

### Offline validation of nokia.isam 1.1.0 (2026-11-29)

Built locally from the downloaded release assets (checksum verified) with networking
disabled, and run as UID 1000 without network, host inventory or credential mounts:
`ansible-galaxy collection list` shows nokia.isam 1.1.0 and ansible.netcommon 8.6.1,
the image labels carry version 1.1.0 and revision `818a1c38`, all 718 installed
collection files match the archive's `FILES.json` checksums, and all 78 module
documentation entries and the connection documentation load. Ansible Core stays
2.19.12. This records local image validation only, not a registry push or AWX rollout.

### Offline validation of nokia.isam 1.0.1 (2026-11-28)

Built locally from the downloaded release assets (checksum verified) with networking
disabled, and run as UID 1000 without network, host inventory or credential mounts:
`ansible-galaxy collection list` shows nokia.isam 1.0.1 and ansible.netcommon 8.6.1,
the image labels carry version 1.0.1 and revision `bdcb664b`, all 718 installed
collection files match the archive's `FILES.json` checksums, and all 78 module
documentation entries and the connection documentation load. Ansible Core stays
2.19.12. This records local image validation only, not a registry push or AWX rollout.

### Offline validation of nokia.isam 1.0.0 (2026-11-28)

Built locally from the downloaded release assets (checksum verified) with networking
disabled, and run as UID 1000 without network, host inventory or credential mounts:
`ansible-galaxy collection list` shows nokia.isam 1.0.0 and ansible.netcommon 8.6.1,
the image labels carry version 1.0.0 and revision `f4eb5b55`, all 78 module
documentation entries and the connection documentation load, and an offline playbook
rendered `isam_interfaces` and parsed `isam_bridges` as the release expects (no
`severity no-value`, no TPID fields). Ansible Core stays 2.19.12. This records local
image validation only, not a registry push or AWX rollout.

### Offline validation of the earlier candidate `ca2b292c` (2026-11-19)

The collection-only candidate was built from the verified archive of `ca2b292c`
and tested as UID 1000 with networking disabled and no host inventory/credential
mounts. All 609 installed collection file checksums matched the archive. All 72
module documentation entries and the connection documentation loaded successfully;
seven module-entrypoint cases covered generic PON, SIP, VLAN rendering/parsing,
security settings and the new statistics action in check mode. The SSH/libssh
backend and connection plugin imported successfully; no device session was opened.

Compared with the previous `9005bca` EE, all non-Nokia collection versions and the
ten checked Python package versions were unchanged, including Ansible Core
2.19.12, Runner 2.4.3, ansible-pylibssh 1.4.0, anytree 2.13.0 and Paramiko 5.0.0.
The actual network-resource base loaded from the explicit ansible.netcommon 8.6.1
installation rather than the older collection bundled with the Ansible package.
This records local image validation only, not a registry push or AWX rollout.
