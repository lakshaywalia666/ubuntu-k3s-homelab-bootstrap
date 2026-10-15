# Ubuntu Homelab Bootstrap

**Status: lab automation source; full host provisioning is not validated in this review.** The supplied Bash script covers Ubuntu setup, Docker, K3s, network configuration, optional storage and a local application stack.

[Portfolio source exercise](https://lakshaywalia.com/demos/browser/?project=ubuntu-homelab-bootstrap)

## Inspect the supplied source

The available script is `bootstrap-homelab-k3s.sh`. References to a second full script in older documentation describe an earlier layout; that file is not supplied.

```bash
docker build -f Dockerfile.demo -t homelab-walkthrough .
docker run --rm -p 127.0.0.1:8080:80 homelab-walkthrough
```

The container only serves a static source walkthrough. It does not execute the bootstrap script or change host networking.

## Configuration and scope

`STATIC_IP` and `GATEWAY_IP` must be supplied for your own lab. Addresses in documentation use the reserved `192.0.2.0/24` example range and must not be copied as a real network configuration. Set Wi-Fi and Samba values through the environment, never in committed source.

Review the script on a disposable VM before execution. It makes root-level changes to networking, services, firewall, storage and reboot behavior. Storage formatting remains opt-in through `CONFIGURE_STORAGE` and `WIPE_STORAGE`. This is a learning project rather than a production security baseline.

Publication checks cover Bash syntax and a static Docker walkthrough. Personal network addresses, local SSH usernames, device details and private author emails were removed from all published branch and tag history.

![The verified static source walkthrough](docs/source-walkthrough.jpg)
