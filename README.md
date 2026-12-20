# Cobbler 4 UEFI PXE

Build an offline UEFI PXE install server with Cobbler 4's official container stack. One seed server serves AlmaLinux 9, Rocky Linux 9, Ubuntu 22.04, and Debian 12, with per-host hostnames and root passwords.

This is the English port of a lab build that was tested end to end on physical hardware. The answer files and the Debian dual-NIC fix are complete. The long-form chapter text is being ported; the current README covers the path and the parts that are easy to get wrong.

## Tested baseline

| Item | Version |
|---|---|
| Seed server | Rocky Linux 9.9 minimal |
| Cobbler source | official `v4.0.4` Compose tree |
| Running cobblerd | `ghcr.io/cobbler/cobblerd:latest` (Cobbler 4.0.5 at test time) |
| Cobbler CLI | Go CLI v1.1.0 |
| Target firmware | UEFI x86_64, Secure Boot off, IPv4 PXE |
| Target systems | AlmaLinux 9, Rocky Linux 9.9, Ubuntu 22.04.5, Debian 12.15 |

Versions drift. `latest` and Debian `current` links move. Record the image digests, ISO checksums, and initrd hashes from your own build.

## Network layout

Use an isolated L2 segment for PXE. Do not connect it to a network that already has a DHCP server.

| Role | Example | Notes |
|---|---|---|
| Management | `eth0`, `198.51.100.10/24` | Admin access, default route, package downloads |
| PXE | `eth1`, `203.0.113.10/24` | Static, no default route |
| DHCP pool | `203.0.113.100-203.0.113.250` | Cobbler-managed |
| Static reservations | outside the DHCP pool | Per-host IPs in Cobbler Systems |

The examples use RFC 5737 addresses. Replace them with your own plan.

## Repository layout

```
.
├── README.md
├── docs/
│   ├── debian-dual-nic.md
│   └── frontend.md
├── frontend/
│   ├── app-config.json
│   └── nginx.conf
├── templates/
│   ├── rhel9-pxe.ks.template
│   ├── ubuntu2204-user-data.jinja
│   ├── ubuntu2204-meta-data.jinja
│   ├── ubuntu2204-network-config.jinja
│   ├── debian12-pxe.preseed.template
│   └── pxe-dod-dhcp.template
└── LICENSE
```

## Quick start

### 1. Seed server packages

```bash
dnf -y install dnf-plugins-core git wget tar rsync xorriso squashfs-tools \
  cpio gzip gnupg2 curl jq python3 policycoreutils-python-utils
```

Install Docker CE and the Compose plugin from Docker's repository, then enable the service:

```bash
dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
dnf -y install docker-ce docker-ce-cli containerd.io docker-compose-plugin
systemctl enable --now docker
```

Configure the PXE interface with a static address and no default route. Keep the default route on the management interface:

```bash
nmcli con mod eth1 ipv4.method manual ipv4.addresses 203.0.113.10/24 ipv4.never-default yes
nmcli con up eth1
firewall-cmd --zone=trusted --add-interface=eth1 --permanent
firewall-cmd --reload
```

### 2. Cobbler stack

Download the official Compose source and the Go CLI:

```bash
BUILD=/root/build
STACK=/opt/cobbler-stack
mkdir -p "$BUILD"
cd "$BUILD"
curl -fsSL -o cobbler-4.0.4.tar.gz \
  https://codeload.github.com/cobbler/cobbler/tar.gz/refs/tags/v4.0.4
tar -xzf cobbler-4.0.4.tar.gz
cp -a cobbler-4.0.4 "$STACK"

curl -fsSL -o cli_Linux_x86_64.tar.gz \
  https://github.com/cobbler/cli/releases/download/v1.1.0/cli_Linux_x86_64.tar.gz
tar -xzf cli_Linux_x86_64.tar.gz -C "$BUILD"
install -m 0755 "$BUILD/cli" /usr/local/bin/cobbler
cobbler --help | head
```

The running image is not the Compose source version. Pull the images, record the digests, and check the version inside the container before trusting the output:

```bash
cd "$STACK"
docker compose pull
docker image inspect --format '{{index .RepoDigests 0}}' \
  ghcr.io/cobbler/cobblerd:latest ghcr.io/cobbler/cobbler-tftp:latest \
  ghcr.io/cobbler/cobbler-dhcp:latest traefik:v3.6
```

The stock image is missing two things the seed server needs: `grub2-mkimage` for `cobbler mkloaders`, and `dhcpd` for `cobbler sync` DHCP validation. Mount them from the host instead of rebuilding the image. The exact paths and the `tftpgen` menu patch are version-specific; check them against your image before starting the stack.

### 3. Install trees

Put each distribution's kernel, initrd, packages, and metadata under the path Cobbler serves. The layout used in the test build:

```
/opt/cobbler-stack/distro-sources/
├── almalinux9/
├── rocky9/
├── ubuntu2204/
└── debian12/
    └── netboot/amd64/{linux,initrd.gz,initrd-trusted.gz}
```

- **AlmaLinux / Rocky**: mount the ISO, copy the whole tree, and verify `.treeinfo`.
- **Ubuntu 22.04**: the installer supports HTTP Range. Serve the ISO and let Cobbler read only the range it needs; do not copy the entire ISO into the TFTP root.
- **Debian 12**: use the official netboot `linux` and `initrd.gz`, not the `install.amd` files from the netinst ISO. The netinst initrd contains `cdrom-detect` and will stop at "Detect and mount installation media". Add the missing installer udebs to the local index, sign the local `Release`, and rebuild `initrd-trusted.gz` with the Realtek firmware and the local mirror key.

The Debian tree is the part that breaks most often. Keep the netboot kernel, installer index, udeb set, and `Release` from the same point release.

### 4. Templates

The six final answer files are in `templates/`. Copy them to `$BUILD`, then register them as Cobbler template objects. The first line of each file is part of the format: `#version=RHEL9` for Kickstart, `#_preseed_V1` for Debian preseed, and `#template=cheetah` for the Ubuntu network config.

The templates mirror the current lab build. They include optional pxe-portal installer hooks (`pxe-bootstrap.sh`); without the portal those hooks fail soft and the install still runs. Site-specific addresses were replaced with `203.0.113.x` examples. `pxe-dod-dhcp.template` is the DHCP template: register it as `pxe-dod-dhcp` with tags `dhcpv4,active`, and replace its subnet, router, and range values with your own.

Register the templates, create four profiles, and bind each profile to its distro UID (not the display name):

```bash
cobbler profile add --name=rocky9-pxe --distro=<distro-uid> \
  --autoinstall=rhel9-pxe.ks.template --enable-menu=true
cobbler profile add --name=ubuntu2204-pxe --distro=<distro-uid> \
  --autoinstall=ubuntu2204-user-data --enable-menu=true
cobbler profile add --name=debian12-pxe --distro=<distro-uid> \
  --autoinstall=debian12-pxe.preseed.template --enable-menu=true \
  --kernel-options-json '{"nomodeset":null,"netcfg/no_default_route":"true","netcfg/get_nameservers":"203.0.113.10","netcfg/link_wait_timeout":"30","netcfg/dhcp_timeout":"60"}'
```

For a registered host, create a System with its MAC, hostname, profile, and a SHA-512 crypt root hash. Do not mark the interface as `management`: Cobbler would append `netcfg/choose_interface=<logical-name>` to the Debian kernel line, and the real NIC name (`enp2s0`, `enp3s0`) will not match it.

```bash
cobbler system add --name=srv-001 --profile=rocky9-pxe \
  --mac=02:00:00:00:00:01 --hostname=srv-001 \
  --autoinstall-meta='default_password_crypted=<sha512-crypt-hash>'
cobbler sync
```

### 5. Boot a client

Set the target to UEFI IPv4 PXE, disable Secure Boot, and boot the NIC that is connected to the PXE segment. The GRUB menu should show the four profiles. A registered MAC gets its per-host entry; an unregistered MAC follows the default profile.

After the install, check:

```bash
# On the target
ip -br addr
cat /etc/os-release
systemctl status

# On the seed server
cobbler system report --name=srv-001 | grep -i netboot
```

`netboot_enabled: false` means the Cobbler `nopxe` hook ran and the machine will boot from local disk next time.

## Debian dual-NIC fix

If Debian stops at `Network autoconfiguration failed` on one port while the other port installs fine, the installer is picking the wrong NIC. `netcfg/choose_interface=auto` can select the alphabetically first port before its link comes up. On Realtek NICs the carrier can take 2–3 seconds, so the installer runs DHCP on a port with no link.

The fix is an initrd hook that runs before `netcfg`, brings each NIC up, checks `/sys/class/net/*/carrier`, and writes the first port with a link into `netcfg/choose_interface`. It does not hard-code interface names.

See [docs/debian-dual-nic.md](docs/debian-dual-nic.md) for the full build, verification, install, and rollback commands.

## Web UI

If you want a browser UI for distros, profiles, and systems, use the official `cobbler/cobbler-web` container. You do not need to write a frontend; the only file you add is `app-config.json`, mounted at `/config/app-config.json`.

See [docs/frontend.md](docs/frontend.md) for the container command, reverse proxy, and login notes.

Drop-in examples:

- [`frontend/app-config.json`](frontend/app-config.json): point the UI at your Cobbler API.
- [`frontend/nginx.conf`](frontend/nginx.conf): serve the UI and the API on one origin.

## Troubleshooting

| Symptom | Check |
|---|---|
| `Detect and mount installation media` | You used the netinst `install.amd` initrd. Use the official netboot `initrd.gz` and point the Distro at `initrd-trusted.gz`. |
| Debian stops at `Network autoconfiguration failed` | See the dual-NIC fix above. Confirm `pxe-pick-nic: link on ...` in the installer log. |
| `Continue without a default route?` | Put `netcfg/no_default_route=true` and `netcfg/get_nameservers=<PXE_IP>` in the Profile kernel options, not only in the preseed. |
| `netcfg/choose_interface=eth0` in the kernel line | A System interface is marked `management=true`. Set it to false and sync. |
| RHEL install finishes but the portal shows no `install_done` | The Kickstart `%pre` / `%post` block is missing `%end`. Anaconda swallows the rest of the block. |
| Debian report returns HTTP 400 | The generated wgetrc has `header = "Authorization: ..."` with quotes. Remove the quotes. |
| `docker compose logs dhcp` is empty | dhcpd does not log to the container's stdout. Read `/var/lib/dhcp/db/dhcpd.leases` or the host syslog. |
| `cobbler sync` restarts DHCP in a loop | `eth1` has no carrier or no IPv4 address. Give it the static address before syncing. |

## Security

- Every answer file wipes the target disk without confirmation. Keep data disks disconnected.
- The default GRUB timeout is short once you arm a default profile. An unknown MAC can be wiped automatically.
- Cobbler mounts the Docker socket. A compromised container is equivalent to host root.
- The API, HTTP, TFTP, and DHCP services are designed for an isolated install network. Do not expose them to an office or production LAN.
- The Debian local mirror uses a private key on the seed server. Encrypt backups; do not commit the key.
- The repository contains no credentials. Replace every placeholder (`203.0.113.10`, `<sha512-crypt-hash>`, `<distro-uid>`) before use.

## License

MIT. See [LICENSE](LICENSE).
