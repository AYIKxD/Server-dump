# ares / aresin | Android 17 post-boot repair brief

**29 December 2026 · crDroid 13.2 · live ADB and matching OTA**

Start with the MediaTek connectivity drivers. **Wi-Fi, Bluetooth and GNSS all fail before normal radio operation. The shipped vendor init scripts require six absent kernel modules.** The kernel also lacks usable built-in replacements. **Read [KERNEL-PORT.md](KERNEL-PORT.md) first.** The two requested repositories identify an existing 4.19 built-in driver port and two missing config selections. Use that path first, then test all three radios together. There is a separate, directly patchable Mali power HAL path error. The audio DSP logger also retries continuously.

This is a diagnostic handoff for the build host. Both public reference repositories were inspected. The exact server working tree remains unavailable. No tree, device partition or persistent policy was patched. The power hint diff was tested on a copy of the packaged JSON. The radio fix requires a server build. The ADSP diff is an optional, separate experiment.

## Evidence and build identity

- Slot A booted a user build, SDK 37, CP2A.260605.016. SELinux enforcing, authenticated ADB, no root. Boot animation ended at 46.068 seconds on this boot. System server, SurfaceFlinger and audioserver stayed up across testing. The available events recorded two Bluetooth native crashes and no app ANR. Log buffers rotate.
- The boot SKU is **aresin / India**. Vendor model M2104K10I, framework model M2012K10C and Bluetooth name Redmi K40 Gaming. Keep unified OTA compatibility for both SKUs. Review where product identity and default names come from. This device uses the non-NFC SKU path. The packaged init override enables the ST NFC service only for ares. NFC is absent from the active feature list. Check that variant separately.
- Matching file is `crDroidAndroid-17.0-20261228-ares-v13.2-DIAG-AUDIOFIX.zip`. System incremental 1798486757, vendor 1798416932, boot image 1798407228. The stock-style Android 12 fingerprint is misleading here. The vendor build time and live file list agree with this package. The OTA boot and vendor images were reconstructed and SHA-256 verified against payload metadata. Its embedded kernel config exactly matches live /proc/config.gz. Live partitions were not raw-read.
- Keep the working boot setup as the baseline. The packaged DTB is 213,211 bytes. Historical bootloop/slot notes and the previous 4.14 vendor sample describe earlier installations. There is no basis here for a wipe, a slot switch or a DTB rollback.
- See **01-build.txt** for the config hash, manifest hashes, init commands, node permissions and module inventory. **02-radio.txt** contains the failure sequence. **03-secondary.txt** contains power and policy evidence. **04-smoke.txt** has test results. **running-kernel.config** is the exact decompressed live config.

## P0 · Rebuild and package the connectivity stack

### Direct observations

The live release is `4.19.325-cip137-st21-831316-g104692b1bf18-dirty`. Neither /proc/modules nor the platform driver links show an active connectivity stack. Platform devices 18000000.consys, .bt, .gps and .wifi exist, with no driver symlinks. The loader is running but keeps receiving ENOENT on /dev/conninfra_dev at roughly 300 ms intervals. The counter exceeded 2,600. vendor.connsys.driver.ready stayed at no. wlan_assistant can run independently as a class main service.

| Path through the stack | Evidence during active testing |
| --- | --- |
| Wi-Fi | Global wifi_on=1 and airplane mode off. Repeated CMD_STA_START_FAILURE and WifiNative recovery. After toggle, driver state control returned ENOENT, followed by driver load and firmware controller failures. Packaged lib64/libwifi-hal.so references /dev/wmtWifi. That node and wlan0 are absent. |
| Bluetooth | The MediaTek HAL loaded its vendor library, retried /dev/stpbt three times with errno 2, then reported invalid fd and Initialize failed. com.android.bluetooth aborted in hci_hal_impl_android.cc:103, waitForInitialization. A previous tombstone matches the controlled retry. |
| GPS / GNSS | A location request reached MNLD. Opening /dev/gpsdl0 failed through retry 21. The daemon timed out, exited and restarted, PID 1095 to 6782. Its replacement also failed on /dev/gps_pwr and /dev/gps_emi. /dev/gpsdl1 is absent too. This is a driver failure independent of satellite visibility. |

Wi-Fi, Bluetooth HCI and GNSS AIDL services are registered. Firmware/config files for soc3_0 exist. Their compatibility can only be tested after the drivers bind. A missing optional BT name config was logged, but execution reached the vendor library and failed on its device node. Supplicant, AP mode, Bluetooth profiles, pairing storage and satellite reception are downstream.

### Exact file contract from vendor/build.prop and vendor/etc/init

| Init file | Trigger in this image | Required file below /vendor/lib/modules |
| --- | --- | --- |
| init.connfem.rc | boot | connfem.ko |
| init.conninfra.rc | boot | conninfra.ko |
| init.bt_drv.rc | driver.ready=no **and** yes | bt_drv_6893.ko |
| init.gps_drv.rc | driver.ready=yes | gps_drv.ko |
| init.wlan_drv.rc | driver.ready=yes | wmt_chrdev_wifi.ko then wlan_drv_gen4m.ko |

The property expansions are ro.vendor.bt.platform=6893, ro.vendor.gps.chrdev=gps_drv, ro.vendor.wlan.chrdev=wmt_chrdev_wifi and ro.vendor.wlan.gen=gen4m. They were read from the extracted build.prop. Some are invisible to the shell.

The entire vendor image contains only kheaders, lcd, mt6357-accdet, mt6359-accdet, tcp_htcp and tcp_westwood modules. modules.dep lists those six. modules.load is empty. The boot ramdisk contains no .ko in its parsed cpio and the OTA has no separate vendor_dlkm partition. The live init scripts explicitly use insmod, so filling modules.load alone cannot repair missing files. Node permissions and SELinux contexts already exist for the key paths. No evidence here supports disabling enforcement or creating device nodes by hand.

### Server action

Use [the built-in port guide](KERNEL-PORT.md), ares-connectivity.config and check_builtin.py. The named .ko files describe what the existing vendor image tries to load. A complete built-in kernel plus matching init changes replaces this contract. The previous Xiaomi binaries in the recovery archive have 4.14.186 vermagic. Keep them out of this 4.19 build.

Only if the server intentionally stays modular, build the complete matching modules from source with the same compiler, .config, kernel release and full Module.symvers. CONFIG_MODVERSIONS=y. Wire all outputs and dependencies into the branch's vendor module rules and verify their final installed paths. Check modpost, depmod, actual load order, the BT no/yes dual trigger and the readiness handshake. Do not force-load incompatible objects. Run the following on the unpacked vendor image, replacing the paths for the current build.

~~~sh
python3 check_modular_vendor.py "$PRODUCT_OUT/vendor" "$(cat "$KOUT/include/config/kernel.release")"
~~~

The modular check assumes the original RC contract and checks ELF metadata and hint paths. It flags six absent files and three stale GPU paths in this OTA. It does not validate symbol CRCs. Both approaches require fresh boot logs and functional testing.

## P1 · Correct the power HAL GPU paths

**Verified mismatch.** vendor/etc/powerhint.json lines 152, 162 and 174 use 13040000.mali. The kernel exposes the same three files under 13000000.mali, labeled sysfs_gpu. The power service runs as root and the packaged policy includes hal_power_default write access to sysfs_gpu. A single retained log snapshot contained 2,913 failed writes, 971 per node. Rendering itself worked.

Apply **powerhint.patch** in the directory containing the source powerhint.json copied to this product. Locate it by searching for 13040000.mali and the three hint names. Scope the change to ares if a common file serves other SoCs. The patch changes only GPUSchedMode, GPUSchedPeriod and GPUDVFSInterval paths. It applied cleanly to a copy of this OTA's JSON. Verify actual write success and value reset under launch, touch, idle and sustained load. CPU policies 0, 4 and 7 exist. The hints target 0 and 4. Profile before adding prime-core tuning.

## P1 · Investigate the audio DSP logger loop

Two separate kernel snapshots showed **3,107 resync failures in 164.5 seconds** and **2,816 in 149.3 seconds**, both cores affected. The logger reports zero size, addresses 0x7ac60000 and 0x7ace0000 and the same header values. Resume and delayed suspend work repeats alongside it. This floods the log and may add work. Battery drain and audible corruption have not been established.

See [the source comparison and guarded ADSP experiment](KERNEL-PORT.md) and 05-kernel.txt. The packaged kernel sends 48 bytes where the older ares tree sends 24. Check the firmware ABI first. Search the kernel for adsp_logger_init_handler, the literal resync fail msg and the resync sender. CONFIG_MTK_AUDIODSP_SUPPORT and CONFIG_MTK_AUDIODSP_LEGACY are enabled. Compare the exact audio_dsp payload against the expected 4.19 DSP protocol. Trace the IPI message length, shared-memory layout, per-core offsets, initialization order, acknowledgment and retry scheduling. Check reserved memory against the actual DTB and DTBO. Determine if zero size is a protocol error, transient initialization or an unsupported logger. Fix the handshake and bound repeated retries with backoff. Keep audio processing and legitimate reset recovery intact. Do not just hide the prints. Retest cold boot, playback, calls, mic, offload and suspend. Silent PCM advanced normally in this session.

## P2 · Targeted policy, init and product cleanup

These are observed errors or inconsistencies. User impact still needs the listed tests. Keep SELinux enforcing. Do not grant blanket access to sysfs, default properties, persist, app processes or the TEE.

| Observation | Tree action and verification |
| --- | --- |
| system_suspend cannot read musb-hdrc wakeup statistics. Live subtree has generic sysfs label. | Check genfs_contexts for the actual prefix /devices/platform/musb-hdrc/wakeup. Use the existing sysfs_wakeup type where appropriate. Confirm the leaf labels and readback. Avoid hardcoding wakeup123. Battery history shows substantial screen-off sleep, so a total suspend failure is unsupported. |
| Nine init setattr denials on RGB brightness. | Reconcile system_ext/etc/init/init.xiaomiparts.rc, vendor/etc/init/hw/init.project.rc and init.mt6893.rc. Choose one owner for RGB DAC setup, verify real LED paths, the executing domain and narrow type-specific permissions. Test all colors, breathing, notifications and game keys. /dev/gamekey and /dev/xiaomi-touch already have system ownership. |
| vendor_init hits hundreds of persist/goodix directory search errors during calibration chmod/chown. | Inspect init.fingerprint.rc and fingerprint SKU selection. Avoid running a long Goodix mutation list where inapplicable. Use a scoped supported owner for necessary initialization. Resolve conflicting 0660 and 0666 rules for goodix_fp and gps_emi. Do not delete or rewrite calibration. Fingerprint history recorded a successful unlock and zero HAL deaths here. |
| Vendor init denied setting seven properties. | Remove duplicate vendor overrides for ro.debuggable, ro.adb.secure and ro.apk_verity.mode. The packaged vendor requests ro.debuggable=1 while effective user build has 0. Preserve normal build-type controls and secure ADB. Check the owning partition and supported property contexts for bluetooth.device_id.vendor_id, ro.mtk_cam_stereo_camera_support, ro.vendor.dolby.dax.version and ro.mtk_key_manager_support. Move, map or retire each according to its consumer. |
| Camera HAL and mnld read default_prop, media codec list generator reads vendor_default_prop, vendor_init writes vendor_de, vold reads a persist directory. | Identify actual keys and paths from early logs. Check legacy init.mt6893.rc creation of /data/vendor_de/meta and mddb. Use supported vendor directories and precise labels. Review camera debug probes of /data/local/tmp without granting camera access to shell files. |
| fidoca_isee, mlipayd_isee and mtd_isee denied read/write to isee_tee0. | Verify the SKU and TEE backend, supported proprietary components, existing HAL policy and least privilege. Drop unused integrations if appropriate. Test intended secure services individually. These denials do not establish failure of Android Keystore or payments. |
| Boot diagnostic process denied getattr on other process directories. | Restrict collection to explicitly needed diagnostic data on private builds. Remove ares_bootdiag and any diagnostic key provisioning from release variants. Ignore denials from ADB inspection when deriving production policy. |
| Radio and setup warnings | Investigate the non-protected org.codeaurora.intent.action.RADIO_POWER_STATE broadcast on this MTK product, RILMUXD fsync EINVAL and one early MtkInCallService data directory warning. Its data directory exists afterward. Test with SIMs before changing RIL. Repeated com.google.android.setupwizard.partner lookups on a Lineage setup build should use a cached optional provider/fallback. Remove stale debug dependencies where feasible. |
| Product consistency and permissions | Check variant-specific display name, Bluetooth default name and fingerprint overrides independently of radio bring-up. Check the unused FM path only if offered. Review init.project.rc creating /data/vendor/wlan_logs mode 0777 and limit access to required producers. Validate the ares NFC variant separately. |

The early USB, LineageHardware, supervision and virtualdevice lookup warnings resolved to published services later. Wi-Fi Aware lookup warnings occurred with shell commands and that feature is not advertised. Neither explains the transport failures. The raw boot reason lk_crash coexists with a previous shutdown log ending in userrequested. Verify only if unexpected reboots recur.

See **TEST-PLAN.md** for coverage, remaining tests and release criteria.
