# a52sxq realboot DUMP

Input for perf_neon-builder's a52sxq lineage612 build (the 6.12 tree's realboot step).

- boot.img, vendor_boot.img, dtbo.img: PixelOS_a52sxq-17.0-20261119-0929
- vbmeta.img: the phone's vbmeta partition (flags 3)
- live.dtb: /sys/firmware/fdt of a PixelOS boot on 5.4, with the phone's identifiers blanked:
  androidboot.serialno, androidboot.ap_serial, androidboot.kg.ap and androidboot.em.did
  are zeros of the same length, and /chosen/kaslr-seed is zeroed. Nothing else in the blob changed.
