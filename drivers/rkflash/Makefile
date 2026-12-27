# SPDX-License-Identifier: GPL-2.0

obj-$(CONFIG_RK_SFTL) += rkflash_blk.o rkflash_debug.o rksfc_base.o
obj-$(CONFIG_RK_SFTL) += sfc_nand_boot.o sfc_nand.o sfc.o
obj-$(CONFIG_RK_SFTL) += rk_vendor_storage.o rksftl.o

rksftl-y := rk_sftl_arm_v7_thumb.o

# The prebuilt SFTL calls __gnu_mcount_nc (-pg); satisfy the reference with a
# no-op stub when the function tracer is disabled.
ifndef CONFIG_FUNCTION_TRACER
rksftl-y += mcount_stub.o
endif
