# Kernel source comparison and proposed port

## First choice for this build

Use the **4.19 built-in connectivity integration** in [xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19 at 839f250a](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/tree/839f250a8239941ed2b9db0bd4930164f5fbffba/drivers/misc/mediatek/connectivity). Keep the working ares kernel, DTB, display, touch, fingerprint and boot fixes. Port the connectivity changes as a focused series. The reference branch is lineage-24.0, kernel 4.19.325. Its agate defconfig is a reference for this subsystem only. The server checkout that produced g104692b1bf18-dirty has not been inspected.

The second reference is [kernel_xiaomi_mt6893 lineage-23.2, 4.14.336, ares_defconfig](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893/blob/aeb1327b1c73dfe71c4d0e184e5c1c419ee7291f/arch/arm64/configs/ares_defconfig#L162-L177). Use it to cross-check ares board choices. It is a different kernel ABI.

### What the sources settle

1. The 4.14 ares config and [4.19 agate config](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/blob/839f250a8239941ed2b9db0bd4930164f5fbffba/arch/arm64/configs/agate_defconfig#L152-L165) both select **CONFIG_MTK_CONNFEM=y** and **CONFIG_WLAN_DRV_BUILD_IN=y**. Neither symbol is present at all in the exact running config. Both reference configs combine MACH_MT6893 with MTK_PLATFORM="mt6885". Preserve this shared platform mapping. The generic k6893v1_64_k419_defconfig omits the two important selections.
2. Both new options are defined in [connectivity/Kconfig](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/blob/839f250a8239941ed2b9db0bd4930164f5fbffba/drivers/misc/mediatek/connectivity/Kconfig#L434-L484). The shipping kernel has MTK_COMBO=y and the other principal selectors enabled. The total absence of the two options suggests missing integration or Kconfig inclusion in the server source. Confirm before adding the fragment. A flag unknown to Kconfig will disappear on regeneration.
3. [4.19 connectivity/Makefile lines 50–74](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/blob/839f250a8239941ed2b9db0bd4930164f5fbffba/drivers/misc/mediatek/connectivity/Makefile#L50-L74) sets the built-in WCN macros, AXI, SOC3_0, 6893 BT/WLAN IDs and Connac 2, then enters the real driver directories. Both [ConnFEM](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/blob/839f250a8239941ed2b9db0bd4930164f5fbffba/drivers/misc/mediatek/connectivity/connfem/Kbuild#L44-L45) and [GPS](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/blob/839f250a8239941ed2b9db0bd4930164f5fbffba/drivers/misc/mediatek/connectivity/gps/Makefile#L68-L125) use obj-y. The 6893 GPS path selects data link with ConnInfra. This tree is designed to work without the six separate .ko files when built in.
4. The actual OTA kernel has only two conninfra-named adapter symbols in its compressed symbol table. It lacks all four subdriver init names and corresponding device-name strings. The OTA base DTB already describes mediatek,mt6893-consys, mediatek,wifi, mediatek,bt and mediatek,mt6885-gps, matching the reference [mt6893.dts](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/blob/839f250a8239941ed2b9db0bd4930164f5fbffba/arch/arm64/boot/dts/mediatek/mt6893.dts#L6433-L6534). See 05-kernel.txt. This is much stronger evidence of missing compiled drivers than of a bad board DT.

## Port recipe for the build agent

Use a separate worktree or branch and inspect the diff against your tree first. The following commands fetch the reference without applying changes.

~~~sh
ref=839f250a8239941ed2b9db0bd4930164f5fbffba
c=drivers/misc/mediatek/connectivity
git fetch --no-tags https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19.git refs/heads/lineage-24.0
git cat-file -e "$ref^{commit}"
git diff --stat HEAD "$ref" -- "$c" drivers/misc/mediatek/Makefile
git log --reverse --oneline 8cdac1869^..5caf89ca1
git grep -nE 'config (WLAN_DRV_BUILD_IN|MTK_CONNFEM)|conninfra/|wlan/core/gen4m/' HEAD -- "$c"
~~~

If the server has only the adapter, use the following sequence as a porting guide. If the series is already present, start with the config and link check. Check for dependencies and local modifications before applying individual commits.

| Reference | Reason to inspect |
| --- | --- |
| [8cdac1869](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/commit/8cdac1869dd42a7a0aa0fb0aeaf5d07b0013aa6a) through [5caf89ca1](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/commit/5caf89ca1c9fc170434ac4543df8f024de9a36c3), inclusive | The 19-commit series spans 2,530 changed paths. All except .gitignore are below connectivity. It imports the real sources (86b53443e), integrates Kbuild (ac066f553), introduces the selector (397a6a4ea), fixes BT platform and built-in initialization (eb10f7465, 04380b1d7), gen4m detection (4b88acfa3), ConnFEM/GPS (1f81f015d), and compile and runtime fixes. Avoid importing only the final config or only the Kconfig change. Review power and logging policy separately. |
| [85e5dae7](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/commit/85e5dae72487fcecde34707fa10f148d4e330945) and [d6c13f6e](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/commit/d6c13f6ece4c430de6fc9def4c85e1f47c4f81c0) | Preserve the correct build variables and SoC HIF/WMT adapter integration. Avoid turning on the legacy UART/SDIO stack merely because MTK_COMBO_COMM is unset. Compare the entire pinned subtree for subsequent fixes. |
| [810c5792](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/commit/810c579289aaac905d19b79a55f686bcadda6593) | Important follow-up for gen4m AXI. If probe reports -16 in axiDmaSetup, check whether the core has already attached the same coherent pool. This change handles that specific -EBUSY and preserves other errors. The OTA DTB has a wifi memory-region. No such probe failure was observed yet because the driver is absent. This fix is in the checked 4.19 lineage-24.0 branch. |
| [835a82e1](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/commit/835a82e1a1235616e3c27374849272ea2362467a) and [22420b4a](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/commit/22420b4a1f17ad7eda8d90f46565ad4bdd163f5d) | Already inside the 19-commit range. Include reconnect and suspend/resume in regression tests. These target later behavior, not the current missing device node. |

Do not wholesale replace the device kernel with agate. Check the include paths, MTK exports, build warnings, memory layout, LTO/CFI and the resulting boot image size. Resolve dependencies rather than suppressing unresolved symbols.

### Build and init checks

- Merge **ares-connectivity.config** into the actual ares defconfig or last fragment after importing the sources. Run the existing kernel build's normal olddefconfig flow and inspect the resulting .config. Preserve MTK_BTIF, MTK_COMBO, MTK_COMBO_CHIP_CONSYS_6893, MTK_COMBO_BT/GPS/WIFI, CFG80211, MTK_GPS_SUPPORT and MTK_GPS_EMI as y.
- Inspect **drivers/misc/mediatek/connectivity/conninfra/drv_init/**. [The dispatch function](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/blob/839f250a8239941ed2b9db0bd4930164f5fbffba/drivers/misc/mediatek/connectivity/conninfra/drv_init/conn_drv_init.c#L14-L46) calls BT, GPS, FM and WLAN. Its per-driver helpers contain weak stubs that can return success when implementations are missing. Check strong text definitions in vmlinux for mtk_wcn_stpbt_drv_init, mtk_wcn_gpsdl_drv_init, mtk_wcn_wmt_wifi_init and mtk_wcn_wlan_gen4_init. Trace no-implementation messages even if ready=yes. The helper also latches its first attempt, so use a cold boot when verifying a fix.
- Keep **init.connectivity.rc, conninfra_loader, the ueventd entries, firmware and the real readiness handshake**. With the built-in macro, [conninfra_dev.c](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/blob/839f250a8239941ed2b9db0bd4930164f5fbffba/drivers/misc/mediatek/connectivity/conninfra/src/conninfra_dev.c#L282-L303) expects CONNINFRA_IOCTL_DO_MODULE_INIT. The loader binary contains the corresponding initialization diagnostic. Removing the loader could leave all four drivers uninitialized. Capture the ioctl result, initial probes and subdriver results.
- Remove just the stale insmod actions in the five packaged RC files from 01-build.txt for the built-in product. Preserve the necessary BT debug ownership and wlan_assistant behavior. Check duplicates from proprietary files and product copies. Avoid a second auto-load. The modular checker is only for an explicitly different, separately built driver layout.
- Run the built-in checker with the generated .config and System.map. It flags weak-only targets and common packaging mistakes. Inspect a filtered map or LTO-localized symbols manually with llvm-nm and the link map before concluding an object is missing.

~~~sh
python3 check_builtin.py "$KOUT/.config" "$KOUT/System.map" --vendor "$PRODUCT_OUT/vendor"
~~~

### ADSP logger protocol hypothesis and isolated experiment

The [4.14 ares-family logger callbacks](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893/blob/aeb1327b1c73dfe71c4d0e184e5c1c419ee7291f/drivers/misc/mediatek/adsp/mt6885/adsp_platform_driver.c#L391-L431) send six 32-bit words. The [4.19 callbacks](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/blob/839f250a8239941ed2b9db0bd4930164f5fbffba/drivers/misc/mediatek/adsp/mt6885/adsp_platform_driver.c#L389-L431) send six 64-bit words. The packaged boot kernel was checked independently. It passes 48 bytes on each core. The [common_v2 handler](https://github.com/xiaomi-mt6893-dev/kernel_xiaomi_mt6893-4.19/blob/839f250a8239941ed2b9db0bd4930164f5fbffba/drivers/misc/mediatek/adsp/common_v2/adsp_logger.c#L143-L167) schedules a 100 ms retry on extended responses, consistent with the observed rate.

An older receiver reading 32-bit pairs would interpret the high half of the first address as the size. For 0x7ac60000 and 0x7ace0000 that high half is zero, exactly what it reports. The packaged base DTB reserves 0x80000 for each logger, and the two reported addresses are that far apart. This makes a protocol width mismatch a strong lead. The receiver ABI remains unconfirmed. The active MTK_AUDIODSP_LEGACY=y option alone does not change these sends.

**adsp-ipi32-experiment.patch** is a separate opt-in diagnostic diff for the 4.19 kernel root. Check against the server source first. Verify the shipped audio_dsp version and expected protocol before enabling. Do not mix this experiment into the first radio build. It adds a default-off MTK_ADSP_LOGGER_IPI32_TEST option requiring legacy audio and MT6893. With it enabled, it validates all three region pairs, rejects 32-bit overflow and sends 24 bytes for this logger IPI only. Other DSP messages are unchanged. Compare both cores with the same firmware, and confirm logger initialization, core dump region registration, audio, suspend and resume. Revert if errors or regressions remain. Avoid changing shared memory definitions globally.

The diff passed git apply --check against the pinned source. The helper passed isolated host C tests for both payload sizes, both core IDs and oversized address, length and end-of-range rejection. No full kernel compilation, device flash or firmware-side validation was performed.
