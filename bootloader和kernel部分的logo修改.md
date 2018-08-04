
路径：vendor/mediatek/proprietary/bootable/bootloader/lk/dev/logo/hd720
修改HD720_kernel.bmp,HD720_uboot.bmp

用这两条命令编译直接烧logo.bin就行了:
 mmm bootable/bootloader/lk:clean-lk  
 mmm bootable/bootloader/lk:lk  