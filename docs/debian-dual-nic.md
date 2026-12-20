# Debian dual-NIC fix: `S34pxe-pick-nic`

## Symptom

One dual-port Realtek machine installs Debian 12 when the cable is in `enp2s0`, and stops at `Network autoconfiguration failed` when the cable is in `enp3s0`.

In the installer shell:

- `enp2s0` is `UP` but has `NO-CARRIER`.
- `enp3s0`, the port with the cable, is not `UP`.
- `udhcpc` keeps sending `broadcasting discover` on `enp2s0`.

Manual checks:

```bash
ip link set enp3s0 up
sleep 3
cat /sys/class/net/enp3s0/carrier
udhcpc -i enp3s0 -n -q -t 5 -T 3
```

If `carrier` is `1` and `udhcpc` gets a lease, the NIC, firmware, cable, and DHCP server are fine. The installer picked the wrong port.

## Root cause

`netcfg/choose_interface=auto` is supposed to pick a port with a link. On this Realtek NIC, the link takes 2–3 seconds to come up after the interface is set `UP`. The installer walks the ports in name order, brings up `enp2s0` first, sees no carrier yet, and falls back to it. DHCP then runs on the port with no cable.

Raising `netcfg/link_wait_timeout` or `netcfg/dhcp_timeout` does not fix this. In the 2026-12-20 test, both were already in the Profile kernel options and the install still failed. They help a slow link or a slow DHCP server; they do not change which port `auto` selects.

## Fix

Append a startup hook to the Debian initrd:

`lib/debian-installer-startup.d/S34pxe-pick-nic`

It runs after `S32env-preseed` (which turns kernel options into debconf values) and before `netcfg`. It walks `/sys/class/net/*`, brings each port up, reads `carrier`, and writes the first port with `carrier=1` into `netcfg/choose_interface`. It waits up to 20 seconds. If no port gets a link, it leaves the value unchanged.

The script does not hard-code `enp2s0` or `enp3s0`.

### Why appending a gzip member works

The kernel accepts multiple gzip members in one initrd file. It decompresses each member and unpacks the cpio archive inside. Appending a member leaves the original bytes untouched, so the backup and rollback are one file copy.

This is different from concatenating two uncompressed cpio archives. That does not work, because only the first archive trailer is recognized. Here the appended block is `cpio | gzip`.

## Build and verify

Run this on the seed server host. The `cobblerd` container does not have `cpio`; do not run the build inside the container.

```bash
source /root/pxe.env
NB="$SRC/debian12/netboot/amd64"        # adjust to your tree
[ -f "$NB/initrd-trusted.gz" ] || { echo "missing $NB/initrd-trusted.gz" >&2; exit 1; }

rm -rf /tmp/nicpick /tmp/nicpick.cpio.gz
mkdir -p /tmp/nicpick/lib/debian-installer-startup.d
chmod 755 /tmp/nicpick/lib /tmp/nicpick/lib/debian-installer-startup.d
cat > /tmp/nicpick/lib/debian-installer-startup.d/S34pxe-pick-nic <<'EOF'
#!/bin/sh
# Pick the NIC that really has link (no hard-coded interface names).
. /usr/share/debconf/confmodule

log() { logger -t pxe-pick-nic "$*" 2>/dev/null || echo "pxe-pick-nic: $*" >&2; }

if db_get netcfg/choose_interface && [ -n "$RET" ] && [ "$RET" != auto ]; then
    log "netcfg/choose_interface already '$RET'; leaving it"
    exit 0
fi

pick=""
i=0
while [ "$i" -lt 20 ]; do
    for d in /sys/class/net/*; do
        n=${d##*/}
        [ "$n" = lo ] && continue
        [ -e "$d/device" ] || continue
        ip link set "$n" up 2>/dev/null
        if [ "$(cat "$d/carrier" 2>/dev/null)" = 1 ]; then
            pick=$n
            break 2
        fi
    done
    sleep 1
    i=$((i+1))
done

if [ -n "$pick" ]; then
    db_set netcfg/choose_interface "$pick"
    log "link on $pick after ${i}s -> netcfg/choose_interface=$pick"
else
    log "no NIC with link within 20s; netcfg/choose_interface left unchanged"
fi
exit 0
EOF
chmod 755 /tmp/nicpick/lib/debian-installer-startup.d/S34pxe-pick-nic
sh -n /tmp/nicpick/lib/debian-installer-startup.d/S34pxe-pick-nic && echo "1) syntax OK"
(cd /tmp/nicpick && find lib | cpio -o -H newc -R 0:0 --quiet | gzip -9 > /tmp/nicpick.cpio.gz)
cat "$NB/initrd-trusted.gz" /tmp/nicpick.cpio.gz > "$NB/initrd-trusted.gz.new"
chmod --reference="$NB/initrd-trusted.gz" "$NB/initrd-trusted.gz.new"
chcon --reference="$NB/initrd-trusted.gz" "$NB/initrd-trusted.gz.new" 2>/dev/null || true
gzip -t "$NB/initrd-trusted.gz.new" && echo "2) gzip OK"
cmp -n "$(stat -c %s "$NB/initrd-trusted.gz")" "$NB/initrd-trusted.gz" "$NB/initrd-trusted.gz.new" && echo "3) original prefix identical"
cmp <(tail -c "$(stat -c %s /tmp/nicpick.cpio.gz)" "$NB/initrd-trusted.gz.new") /tmp/nicpick.cpio.gz && echo "4) appended block identical"
gzip -dc "$NB/initrd-trusted.gz.new" | grep -a -m1 'S34pxe-pick-nic' >/dev/null && echo "5) marker present in combined initrd"
zcat /tmp/nicpick.cpio.gz | cpio -tv 2>/dev/null
```

Only install the new file if `1)` through `5)` all print OK. The five checks prove:

1. The hook script is syntactically valid.
2. The new file is a complete gzip stream.
3. The original initrd prefix is byte-for-byte unchanged.
4. The appended block matches the built block.
5. The combined initrd contains the hook marker.

## Install and roll back

`/srv/www/cobbler/images/debian12-x86_64/initrd-trusted.gz` is a symlink to the source file. Replacing the source file is enough. You do not need `cobbler sync`, and you should not restart the containers.

```bash
source /root/pxe.env
NB="$SRC/debian12/netboot/amd64"
cd "$NB"
cp -p initrd-trusted.gz "initrd-trusted.gz.bak-$(date +%Y%m%d%H%M%S)"
mv -f initrd-trusted.gz.new initrd-trusted.gz
sha256sum initrd-trusted.gz initrd-trusted.gz.bak-*
cd /opt/cobbler-stack && docker compose exec -T cobblerd \
  ls -laL /srv/www/cobbler/images/debian12-x86_64/initrd-trusted.gz
```

The new file's SHA256 should differ from the backup, and the file inside the container should be a few hundred bytes larger.

Rollback:

```bash
source /root/pxe.env
NB="$SRC/debian12/netboot/amd64"
cd "$NB" && mv -f "$(ls -1t initrd-trusted.gz.bak-* | head -1)" initrd-trusted.gz
```

## Verify on a real boot

Boot a machine with the cable in `enp3s0` and run the Debian install. On the installer console, press `Alt+F4` and look for:

```text
pxe-pick-nic: link on enp3s0 after 3s -> netcfg/choose_interface=enp3s0
```

After the install, the same line is in `/var/log/installer/syslog` on the target. Seeing the line plus the installer moving past `Network autoconfiguration failed` is the proof that the hook was used. A successful install alone does not prove it; the installer could have picked the right port by accident.

## Pitfalls

| Problem | What to know |
|---|---|
| `cobblerd` has no `cpio` | Build, `gzip -t`, `cmp`, and `cpio -tv` on the host. The container is only for the final `ls` / `sha256sum`. |
| Assuming the initrd is "official + tail" | The baseline `initrd-trusted.gz` is a repacked file, not the official initrd with a small append. `cmp` against the official file differs at byte 12. Do not try to cut the original out with `tail -c`. |
| Concatenating raw cpio | The kernel only unpacks gzip members. The appended block must be `cpio ... | gzip -9`. |
| Forgetting the executable bit | `debian-installer-startup` only runs files with `+x`. Use `chmod 755`. |
| Writing debconf from a background process | The startup script and the debconf frontend share a pipe. After the script exits, a background `db_set` does nothing. Run synchronously. |
| Wrong hook number | `S34` sits after `S32env-preseed` and before `netcfg`. `S30` is overwritten by `S32`; `S60` is too late. |
| Two ports with a link | The script picks the first one in `/sys/class/net` order. For multi-uplink or multi-subnet hosts, select by MAC or route instead of copying this script unchanged. |
| No link after 20 seconds | The script leaves `auto` in place. Check the cable, switch, and firmware. Do not keep raising the timeout. |
| Running `cobbler sync` after the replace | Not needed. The image directory is a symlink. A sync can restart DHCP; if `eth1` has no carrier, dhcpd can enter a restart loop. |
| Blaming `link_wait_timeout` | The 2026-12-20 22:05 failure had `link_wait_timeout=30` and `dhcp_timeout=60` already set. The hook is the fix. |
