# Pebble production releases

The Checks workflow runs tests on pushes and pull requests. After merging this change, successful pushes to main also publish a commit-tagged GHCR image. The production job passes the registry digest to the server. Publishing starts on merge even if deployment is disabled. Confirm package visibility and permissions before merging.

## Enable only after review

1. Protect main with a required PR review, the tests check and trusted review of workflow changes. In Settings → Environments create production, restrict it to main, assign required reviewers, prevent self-review and disable bypass. Verify a harmless deployment waits for a second person and rejection stops it. If the plan lacks required reviewers, leave PEBBLE_APPROVAL_CONFIGURED unset and use the operator path below. The flag alone cannot enforce approval.
2. On the host, have an administrator verify the active project is pebble, service pebble, using exactly compose.yaml and compose.override.yaml under /opt/pebble. Stop setup if Gmail or other extra overlays are active until they are included in both commands in the helper. Confirm resource limits, credential mounts and the same SQLite volume. Back up the database and confirm a restore procedure. Keep the service account and .env on the host. Verify LOG_LEVEL is INFO or DEBUG and the current bot logs include "INFO __main__: Connected as ". Confirm root can pull the private image with read-only access, the platform matches, and flock and Compose v2 are available.
3. Install the reviewed ops/pebble-release separately as root-owned /usr/local/sbin/pebble-release mode 755. Protect its parent directories, /opt/pebble and all Compose inputs from deployment-user writes. Never execute the helper as root directly from a mutable checkout. Create a dedicated pebble-deploy account without Docker group access or general sudo. Use a dedicated key in a root-managed authorized keys file with this prefix:

       restrict,command="sudo -n /usr/local/sbin/pebble-release \"$SSH_ORIGINAL_COMMAND\"" ssh-ed25519 REPLACE_WITH_PUBLIC_KEY

   Limit sudo via visudo to the installed helper, which accepts one SHA-256 digest and fixes the repository and service.

       pebble-deploy ALL=(root) NOPASSWD: /usr/local/sbin/pebble-release

4. Confirm other SSH authentication paths are disabled for this account. Verify a malformed digest is rejected. Set DEPLOY_HOST (hostname or IPv4), DEPLOY_KNOWN_HOSTS (independently verified host key entry) and DEPLOY_SSH_KEY (dedicated private key) only as production environment secrets. Finally set the repository Actions variable PEBBLE_APPROVAL_CONFIGURED to true. To disable, clear it, cancel pending jobs and revoke the key before changing protection.

## Approve one release

Review the exact main commit, tests, image digest in the publish summary and data compatibility. Approve via Review deployments only during an agreed window. Expect brief downtime. Never start a second bot with the same token. If using the operator path instead, record independent approval of the exact commit and digest, then have an operator run:

    sudo /usr/local/sbin/pebble-release sha256:REPLACE_WITH_64_HEX_DIGITS

The helper writes compose.release.yaml, preserving the base and resource override. It checks the image ID, restart count and Discord login for up to two minutes. This checks startup only. Verify /tasks in a test channel and check for duplicate replies. Once activated, retire the old git pull and rebuild procedure. Always include the release overlay for future Compose operations.

## Recovery

If startup fails the helper tries the previous local image. Exit 1 may mean preflight failure or a restored release. Check the last message. Exit 2 means rollback was not verified. After interruption or rollback failure, pause deployments and compare the logged previous image ID against the local rollback tag before using it. Never use a stale tag. In an authorized root shell in /opt/pebble:

    docker image inspect -f '{{.Id}}' pebble-rollback:previous

Only after the IDs match and the previous code is compatible with current data:

    printf 'services:\n  pebble:\n    image: "pebble-rollback:previous"\n' > compose.release.yaml
    docker compose -p pebble -f compose.yaml -f compose.override.yaml -f compose.release.yaml up -d --no-build --no-deps --pull never pebble

Verify Discord login and /tasks again. Image rollback does not restore SQLite or reverse external actions. Keep the volume and involve the database owner if data recovery is needed.
