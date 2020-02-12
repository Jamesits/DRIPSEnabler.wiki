SSDT table defines the hardware topology of your computer.

# Debugging / Verification

There are a few things that you need to check to make sure your SSDT is correct.

## Boot Windows

The very first step is to get Windows to boot. If Windows resets itself during boot animation, your SSDT is probably wrong. (Next boot Windows might ask you if you want to reset the system; you can ignore it and click "turn off").

## Interl PEP device

In Device Manager (`devmgmt.msc`), check if `Intel(R) Power Engine Plug-in` shows up in `System devices` catagory. This is the first sign your SSDT is working.

## Windows Sleep Study Report

Manually put your computer into sleep for at least 10 minutes. Then generate a sleep report using `powercfg /sleepstudy` and view at `C:\Windows\system32\sleepstudy-report.html`.

Find the last few entries with a title `System Power State: Modern Standby`. If DRIPS is available, there will be a `DRIPS Histogram` followed by some diagnostic data.

* `Unregistered Device`: remove them from SSDT hardware definition; they are not needed or cannot be power managed