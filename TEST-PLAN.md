# Device coverage and next-build acceptance

Use the same aresin hardware and record build ID, kernel release, slot, boot ID locally and elapsed time for each test. Keep logs local until personal data is removed. Match events to the current boot. Test the ares variant independently. This is a single-device investigation and cannot certify a bug-free release.

## What was exercised on 29 December

| Area | Result and limits |
| --- | --- |
| Boot and stability | Boot completed. ADB worked through USB. SELinux enforcing, file encryption reported, thermal HAL ready and status 0. More than 30 minutes of uptime observed. No current system_server, display compositor or audio server restart seen during checks. No reboot, OTA installation, recovery or factory reset attempted. |
| Wi-Fi, Bluetooth, GPS | All three failed on active requests. See 02-radio.txt. One existing Bluetooth crash plus one reproduction. GNSS daemon exited and relaunched after timeout. GPS client removed. Settings restored to Wi-Fi requested on, Bluetooth off and airplane mode off. Actual Wi-Fi remained disabled. |
| Cameras | Six HAL entries, three public cameras. IDs 0, 1 and 2 opened and closed individually. Aperture resolves for stills and video. No frame, picture, recording, autofocus, flash, auxiliary lens or quality test. |
| Audio | Final static PCM tests routed to speaker, 48,000 and 44,100 frames of silence consumed at their respective rates with zero track underruns. An earlier streaming test ran past the end of its buffer and counted one underrun per rate. No audible or microphone test. The DSP retry issue remains. |
| Video and DRM | MTK AVC and HEVC hardware components each encoded and decoded 12 synthetic 640x480 frames through end of stream. Frame counts checked, no visual quality comparison. VP9 decoder instantiated. MediaDrm reported Widevine L1 and ClearKey support. No licenses or protected playback tested. |
| Graphics and display | GLES offscreen clear and readback gave the expected RGBA pixel with no GL error. Vulkan 1.1 enumerated Mali-G77 MC9. 1080x2400, 60/120 Hz modes advertised. Actual mode switching, touch latency, HDR and sustained gaming need testing. |
| Sensors | SensorService listed 29 hardware entries. An NDK test received events from accelerometer, magnetometer, gyro, light, proximity, gravity, linear acceleration, rotation, game rotation and geomagnetic rotation. No nonfinite first component seen. Step counter registered with zero events in a stationary-length sample. Test walking. One proximity event does not verify near/far transitions. |
| Biometrics and input | Fingerprint history shows an accepted authentication and zero HAL deaths. Face provider present without an enrolled face. Touch panel, hardware keys, xm_gamekey, gamekey and Xiaomi touch nodes present. No physical key, biometric challenge or touch accuracy test performed by the probe. |
| Haptics, IR, RGB | Framework haptic history includes finished effects. IR API reports an emitter and six frequency ranges. No IR signal sent. RGB permission errors need hardware tests. |
| Cellular, SIM and NFC | Baseband available, both SIM states ABSENT. Calling, SMS, IMS, packet data and modem recovery untested. NFC follows the non-NFC aresin SKU selection. |
| Power, memory, storage and USB | USB charging and configured ADB observed. Battery reported 68%, 27.6 C on one sample. Screen-off on battery history showed 10m10s elapsed and about 14s CPU uptime. Limited sleep evidence only. About 7.6 million KiB RAM reported normal, zram configured, /data had about 224 GiB available. Read-only EROFS /vendor showing 100% is expected for the packed image. No destructive stress test. |
| Test limitations | Shell-level user build. No direct dmesg or protected boot diagnostics access. Kernel logcat, event buffers, DropBox and extracted images used. Some shell dumps are restricted. Early Java shell attribution and settings-provider errors belonged to the test harness. Corrected audio attribution and native sensor tests succeeded. Temporary probes removed. |

## Build gates

1. Preserve the working boot and existing calibration. Verify the selected .config and final linked implementation using KERNEL-PORT.md. Check boot size, dtbo pairing, target files, VINTF and signed OTA contents after packaging. The phone lacked a shell checkvintf executable. Run the target-files compatibility check on the build host.
2. Use check_builtin.py for the recommended port. Use check_modular_vendor.py only if retaining the original six-file init contract. Ensure powerhint.json resolves to nodes on this kernel. Do not count a clean script result as a hardware pass.
3. Capture early init, kernel, crash, events, system and main logs on a private build. Watch probe errors, missing firmware, unresolved symbols, weak callback fallbacks, unsupported ioctls, SELinux denials, crashes and restarts. Keep diagnostics bounded and strip private build hooks from production.

## After flashing a corrected build

Read-only triage on a connected host, using the selected device. Redact the output before sharing.

~~~sh
adb shell 'uname -r; getenforce; getprop sys.boot_completed; getprop ro.boot.product.hardware.sku; getprop vendor.connsys.driver.ready; getprop init.svc.conninfra_loader; pidof mnld'
adb shell 'ls -lZ /dev/conninfra_dev /dev/wmtWifi /dev/stpbt /dev/gpsdl0 /dev/gpsdl1 /dev/gps_emi /dev/gps_pwr'
adb shell 'ls -l /sys/bus/platform/devices/18000000.*/driver; ls /sys/class/net'
adb shell 'cmd wifi status; dumpsys bluetooth_manager | head -20'
adb shell 'logcat -d -b kernel -b main -b system -b crash' | grep -Ei 'conninfra|connfem|stpbt|wmtWifi|wlan_drv|gpsdl|mnld_gps_start_timeout|adsp_logger_init_handler|libperfmgr|avc:.*denied|fatal signal|unknown symbol'
~~~

- **Cold start**. Repeat three cold boots and two warm reboots. Require boot completion, enforcing policy, actual ConnInfra readiness, correctly owned nodes, and no loader retry or BT tombstone. A successful oneshot loader may be stopped. Compare against fresh logs rather than historical counts.
- **Wi-Fi**. Ten off/on cycles, scan, associate with 2.4 and 5 GHz test APs, WPA2 and WPA3, DHCP, DNS, Internet, MAC randomization, roam, suspend, wake and reconnect. Check Wi-Fi Direct, cast and hotspot with a real client. Confirm wlan0 after enabling.
- **Bluetooth**. Ten cycles with stable ON state, BLE scan and connection, classic pairing, A2DP audio, media controls, microphone in HFP calls, airplane mode transitions, reconnect after reboot, coexistence under Wi-Fi load. Stop at the first repeatable crash and save preceding logs.
- **GNSS**. Confirm both GPS device nodes and auxiliary paths. Start a foreground GPS-only session outdoors. Require satellite updates, a fix, repeatable warm start and stable mnld PID. Run navigation with Bluetooth audio and Wi-Fi connected, then end the request and check idle recovery.
- **Audio, calls and video**. With a test SIM, check incoming and outgoing normal calls, SMS, mobile data, dual SIM, VoLTE, VoWiFi after Wi-Fi works and modem recovery. Check both speakers, earpiece, all microphone paths, USB-C audio, proximity during calls, volume, Dolby, recording and lip sync. Test normal media playback, high-resolution hardware decode and protected playback through an authorized app. Watch for ADSP resync retries during idle, playback and resume.
- **Hardware**. Verify camera preview, focus, image/video capture and torch, multitouch edges, refresh transitions, brightness, rotation, step detection, triggers, AOD, fingerprint unlock after sleep, haptic intensity, IR remote with a receiver and RGB breathing. Verify NFC tags on the NFC-capable SKU.
- **Power and release**. Compare unplugged overnight idle, thermal behavior under a sustained load, charging with a compatible charger, USB MTP, OTG, suspend/resume with radios active, encrypted unlock after reboot, signed update and recovery on a backed-up test device. Check fresh crash/ANR/watchdog counts and relevant AVCs after each phase.
