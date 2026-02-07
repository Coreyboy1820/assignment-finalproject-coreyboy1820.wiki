# Why Modify the Device Tree?
The device tree is how the kernel knows what hardware exists inside of it. It allows for kernel device drivers to stay abstracted away from hardware allocation and make that information, built into the kernel itself. The device tree addition included specifying the GPIO pins which are connected to the rows, and the columns to allow for easy and abstracted use from the device drivers. Then a key mapping was inserted as well which allows for the device driver to easily map the column and row which was pressed, to the data which should be output from the driver. This setup makes it simple to register the keypad as actual keyboard inputs which will allow for typing in our Linux Kernel.

## Key Mapping

| Bits     | Desc     |
|----------|----------|
| 31-24    | Row      |
| 23-16    | Col      |
| 15-0     | Value    |


# Code
```
--- a/arch/arm/boot/dts/broadcom/bcm2711-rpi-4-b.dts
+++ b/arch/arm/boot/dts/broadcom/bcm2711-rpi-4-b.dts
@@ -46,0 +47,44 @@
+
+    keypad: keypad@0 {
+        compatible = "corey,membrane-keypad";
+		reg = <0>;
+
+		pinctrl-names = "default";
+		pinctrl-0 = <&keypad_pins>;
+
+        row-gpios = <
+            &gpio 17 GPIO_ACTIVE_HIGH
+            &gpio 27 GPIO_ACTIVE_HIGH
+            &gpio 23 GPIO_ACTIVE_HIGH
+            &gpio 24 GPIO_ACTIVE_HIGH
+        >;
+
+        col-gpios = <
+            &gpio 22 GPIO_ACTIVE_HIGH
+            &gpio 25 GPIO_ACTIVE_HIGH
+            &gpio 16 GPIO_ACTIVE_HIGH
+            &gpio 26 GPIO_ACTIVE_HIGH
+        >;
+
+        linux,keymap = <
+            0x00000002  /* row 0, col 0 */
+            0x00010003
+            0x00020004
+            0x0003001E
+
+            0x01000005
+            0x01010006
+            0x01020007
+            0x01030030
+
+            0x02000008
+            0x02010009
+            0x0202000A
+            0x0203002E
+
+            0x03000037
+            0x0301000B
+            0x0302020B
+            0x03030020
+        >;
+    };
@@ -142,0 +187,6 @@
+
+		keypad_pins: keypad-pins {
+			brcm,pins = <17 27 23 24 22 25 16 26>;
+			brcm,function = <0>;    /* GPIO */
+			brcm,pull = <1>;        /* pull-down */
+    		};
```

I had found that the best way to modify the device tree was to add a .patch file with the differences listed that I wanted to the following path for the RPI4: buildroot/board/raspberrypi4/patches

I found this after realizing that the device tree on my RPI4 was not correctly updating and that my keypad device was no showing up under /proc/device-tree. 

This was first because when cleaning my linux-custom directory to regenerate the sdimage file with the integrated dtb, I noticed that the code I applied to the existing dts file for the rpi was getting erased. So there was no good way to modify a dts file so it would correctly apply my updates until I figured out how to apply "patches" to the dts files from an external location. 

Additionally, I had to specify that all of the pins that my keypad was using were pull down GPIO's and that they were being used as ordinary GPIO. That is what the last section in the code above is for. I found this when I realized that none of my GPIO's were functioning the way I intended them to. I validated this was the issue when I was initializing the GPIO's in my probe functionality and saw no change to the GPIO values when I ran raspi-gpio get <pin> which was an additional tool I configured into my system in buildroot.