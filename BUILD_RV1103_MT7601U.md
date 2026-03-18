# RV1103 + MT7601U (USB) - Build finale stabile

## Stato finale (15 marzo 2026)
Build completata con successo in WSL con output firmware generato.

Approccio usato:
- USB RV1103 forzata in **host mode** (DTS patch Luckfox)
- firmware blob MT7601U incluso nel rootfs
- **driver kernel mainline `mt7601u`** abilitato (`CONFIG_MT7601U=m`)
- pacchetto driver legacy `mt7601u-openipc` disabilitato (incompatibile con kernel 5.10)

## File pronti in questa cartella
- `openipc.rv1103-nor-lite.tgz` (firmware NOR)
- `openipc.rv1103-nand-lite.tgz` (firmware NAND)
- `zboot.img.rv1103`
- `rootfs.squashfs.rv1103`
- `rootfs.ubi.rv1103`
- `0001-rv1103-mt7601u-mainline.patch` (patch sorgente definitiva)

## Patch principali incluse
1. `br-ext-chip-rockchip/board/rv1106/rv1106.generic.config`
- `CONFIG_MAC80211=m`
- `CONFIG_WLAN=y`
- `CONFIG_WLAN_VENDOR_MEDIATEK=y`
- `CONFIG_MT7601U=m`

2. `br-ext-chip-rockchip/configs/rv1103_lite_defconfig`
- abilita firmware blob MT7601U
- abilita `wpa_supplicant` + `wpa_cli` + `wpa_passphrase`
- rimuove `BR2_PACKAGE_MT7601U_OPENIPC` (driver esterno)

3. `general/overlay/etc/wireless/usb`
- profilo `mt7601u-generic` con fallback `mt7601sta`

4. `general/package/all-patches/linux/0014-rv1103-luckfox-force-usb-host-for-mt7601u.patch`
- DTS `rv1103g-luckfox-pico-plus.dts`: `dr_mode = "host"`

## Build ripetibile (da sorgenti OpenIPC)
```bash
cd /path/to/firmware
git apply /path/to/0001-rv1103-mt7601u-mainline.patch
make BOARD=rv1103_lite build
make BOARD=rv1103_lite repack
```

Output atteso:
- `output/images/openipc.rv1103-nor-lite.tgz`
- `output/images/openipc.rv1103-nand-lite.tgz`

## Dopo il flash
Impostare il profilo Wi-Fi USB:
```bash
fw_setenv wlandev mt7601u-generic
reboot
```

## Verifica runtime
```bash
dmesg | grep -Ei 'mt7601|usb|wlan|cfg80211|mac80211'
lsmod | grep -Ei 'mt7601u|mac80211|cfg80211'
ip link
```
