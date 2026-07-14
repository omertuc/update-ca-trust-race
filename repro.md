# `update-ca-trust` is not safe to run concurrently

Two concurrent `update-ca-trust` invocations fail with
`ln: failed to create symbolic link ... File exists` and a nonzero exit code.

The bug exists on RHEL 9 too, but the collision window is about 100ms — hard
to hit in practice. RHEL 10 added 292 hash symlink operations in
`/etc/pki/tls/certs/`, which grew the runtime from 1.3s to 5.9s and widened
the collision window to the full duration of the run.

## Repro

```sh
# RHEL 10 — fails reliably, even with seconds between the two runs:
podman run --rm registry.access.redhat.com/ubi10/ubi-minimal:latest bash -c \
  'update-ca-trust & sleep 3; update-ca-trust & wait'

# RHEL 9 — no error with 3s delay:
podman run --rm registry.access.redhat.com/ubi9/ubi-minimal:latest bash -c \
  'update-ca-trust & sleep 3; update-ca-trust & wait'

# RHEL 9 — but simultaneous start still fails:
podman run --rm registry.access.redhat.com/ubi9/ubi-minimal:latest bash -c \
  'update-ca-trust & update-ca-trust & wait'
```

Output (RHEL 10):

```
ln: failed to create symbolic link '/etc/pki/tls/certs/002c0b4f.0': File exists
```

## Collision window

Measured by varying the delay between two `update-ca-trust` invocations
(10 trials per delay):

| Delay | RHEL 9 | RHEL 10 |
|-------|--------|---------|
| 0s    | 1/10   | 10/10   |
| 0.1s  | 1/10   | 10/10   |
| 0.2s  | 0/10   | 10/10   |
| 0.5s  | 0/10   | 10/10   |
| 1.0s  | 0/10   | 10/10   |
| 1.5s  | 0/10   | 10/10   |
| 2.0s  | 0/10   | 10/10   |
| 2.5s  | 0/10   | 10/10   |
| 3.0s  | 0/10   | 10/10   |

RHEL 9's window is about 100ms. RHEL 10's is wider than 3 seconds.

To reproduce the table above:

```sh
# Replace the image with ubi9 or ubi10 as needed
podman run --rm registry.access.redhat.com/ubi10/ubi-minimal:latest bash -c '
for delay in 0 0.1 0.2 0.5 1 1.5 2 2.5 3; do
  failures=0
  for i in $(seq 1 10); do
    update-ca-trust 2>/dev/null &
    P1=$!
    sleep $delay
    update-ca-trust 2>/dev/null &
    P2=$!
    wait $P1; R1=$?
    wait $P2; R2=$?
    [ $R1 -ne 0 ] || [ $R2 -ne 0 ] && failures=$((failures+1))
  done
  echo "delay=${delay}s failures=$failures/10"
done
'
```

## Why this matters now

On RHCOS, `coreos-update-ca-trust.service` and LCA's postpivot
(`installation-configuration.service`) both invoke `update-ca-trust`
during boot. On a real RHEL 10 node doing an image-based upgrade
(OCP 5.0.0-ec.2 to 5.0.0-ec.4), the journal shows:

```
Jul 14 01:40:14.430 coreos-update-ca-trust.service starts
Jul 14 01:40:15.033 installation-configuration.service starts
Jul 14 01:40:17.499 LCA calls update-ca-trust
Jul 14 01:40:17.903 coreos-update-ca-trust.service finishes
Jul 14 01:40:19.490 LCA's update-ca-trust fails: ln: failed to create symbolic link '/etc/pki/tls/certs/c44cc0c0.0': File exists
```

600ms apart — well outside RHEL 9's collision window, guaranteed to
collide on RHEL 10. The nonzero exit code causes the entire IBU upgrade
to roll back.

## Workaround (LCA side)

Add `After=coreos-update-ca-trust.service` to
`installation-configuration.service` so LCA's postpivot waits for the
boot-time `update-ca-trust` to finish before calling it again.
