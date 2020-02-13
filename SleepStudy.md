# Windows Sleep Study Report

Manually put your computer into sleep for at least 10 minutes. Then generate a sleep report using `powercfg /sleepstudy` and view at `C:\Windows\system32\sleepstudy-report.html`.

Find the last few entries with a title `System Power State: Modern Standby`. If DRIPS is available, there will be a `DRIPS Histogram` followed by some diagnostic data.

# Common Problems

## Unregistered Device

remove them from SSDT hardware definition; they are not needed or cannot be power managed.


## Unable to sleep

See [Modern standby SleepStudy common problem examples](https://docs.microsoft.com/en-us/windows-hardware/design/device-experiences/modern-standby-sleepstudy-common-problem-examples) and [Prepare software for modern standby](https://docs.microsoft.com/en-us/windows-hardware/design/device-experiences/prepare-software-for-modern-standby)

## Red "Top Offenders" or "Activators"

### DHCP

* If you have virtual network interfaces (VMWare VnetN, etc.) and they are active, no IP configured and no DHCP, this can happen. Allocate static IPs for them or disable them.
* Your NIC might not have DHCP offload capabilities.
