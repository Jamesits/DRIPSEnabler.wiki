SSDT table defines the hardware topology of your computer.

# Debugging

## Windows Sleep Study Report

Generate using `powercfg /sleepstudy` and view at `C:\Windows\system32\sleepstudy-report.html`.

Find entries with a title `System Power State: Modern Standby`. If DRIPS is available, there will be a `DRIPS Histogram` followed by some diagnostic data.

* `Unregistered Device`: remove them from SSDT hardware definition