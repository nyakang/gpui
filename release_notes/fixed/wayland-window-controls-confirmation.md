gpui_platform_linux: expose whether a Wayland toplevel has received its
authoritative `xdg_toplevel.wm_capabilities` event, so clients do not enable
window controls while compositor capabilities are still unknown.
