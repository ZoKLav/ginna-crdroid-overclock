# crDroid Ginna Overclock Kernel

I’m literally just seeing how far I can push this Moto E before things start exploding.

My Moto E 2020 (`ginna`) booted crDroid 6.15 with this kernel, and CPU-Z showed all four performance cores at **2.208 GHz** with the kernel set to **990 mV**. It adds `interactive` and `ondemand_fast` and keeps the Chipone touchscreen fix.

![CPU-Z showing the four performance cores at 2.208 GHz](screenshots/Screenshot_20261207-230548091.jpg)

## How to install

For the Moto E 2020 (`ginna`) already running **crDroid 6.15 (Android 10, 2021-02-15)** with an unlocked bootloader. Download `ginna-crdroid-all8-2496-gpu900-boot.img` and keep your known-good crDroid `boot.img` handy for rollback.

Reboot into the bootloader and run these from the folder containing the image:

```sh
fastboot getvar current-slot
fastboot flash boot ginna-crdroid-all8-2496-gpu900-boot.img
```

Record the slot shown by the first command. If the flash succeeds, run `fastboot reboot`. If Android fails to start, flash your known-good `boot.img` back to the same slot. [Android Fastboot slot documentation](https://source.android.com/docs/core/ota/ab/ab_implement#kernel-slot-arguments)

Based on [ixmoe’s SDM632 kernel](https://github.com/ixmoe/android_kernel_motorola_sdm632).
