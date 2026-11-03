# romstartup - the Kickstart-ROM startup resident (see usbromstart.c for the shape).
#
# Never installed on the Amiga: it exists only to be linked into a Kickstart image by
# scripts/build-kickstart.py, which takes it from the build tree - or, in the shipped
# archive, from the ROM/ drawer it is packaged into (cmake/Packaging.cmake).

# The default host controller baked into the resident's patchable slot. Changing it
# here is rarely what you want: the ROM image is assembled from whatever modules the
# builder hands to scripts/build-kickstart.py, and that script's --hcd flag rewrites
# the name per image with no rebuild. This is only the fallback for an image built
# without it.
set(ROMSTART_HCD "xhci.device" CACHE STRING
    "Default host-controller device name (build-kickstart.py --hcd overrides per image)")

# The host controller added instead on a BCM2837 board (Raspberry Pi 3 family, DWC2
# USB), decided at boot from the Emu68 devicetree. Empty: every board gets ROMSTART_HCD.
# build-kickstart.py --hcd-bcm2837 sets it per image.
set(ROMSTART_HCD_BCM2837 "" CACHE STRING
    "Host controller for BCM2837 boards, empty for none (build-kickstart.py --hcd-bcm2837 overrides per image)")

# devicetree.resource inlines: the resident reads the SoC from the Emu68 devicetree.
generate_sfd_headers(devicetree DEVICETREE_GEN_DIR)

add_executable(usbromstart
    usbromstart.c
    )
add_dependencies(usbromstart neptune_sfd_headers neptune_class_sfd_headers devicetree_sfd_headers)

target_compile_options(usbromstart PRIVATE -Os -ffreestanding)

target_compile_definitions(usbromstart PRIVATE
    __NOLIBBASE__
    NEPTUNE_BASE_NAME=ps
    ROMSTART_HCD_NAME="${ROMSTART_HCD}"
    ROMSTART_HCD_BCM2837_NAME="${ROMSTART_HCD_BCM2837}")

target_include_directories(usbromstart PRIVATE
    ${PROJECT_SOURCE_DIR}/include
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${DEVICETREE_GEN_DIR})

# neptune_class_headers: the resident asks massstorage.class directly whether a medium is
# still coming up (UCM_MediaPending, inline LVO macros).
target_link_libraries(usbromstart PRIVATE neptune_headers neptune_class_headers
    -Wl,--start-group -lc -lgcc -Wl,--end-group)

# Linker entry point: a resident module is data to the loader, never a program.
# The entry point is ENTRY() in ldscripts/module.lds, together with the placement of
# .text.entry -- stating it here too would be a second, silently divergent source.
target_link_options(usbromstart PRIVATE
    -nostdlib -nostartfiles -s)

nep_debug_finalize(usbromstart)   # links -ldebug only for the serial backend
nep_module_layout(usbromstart)
