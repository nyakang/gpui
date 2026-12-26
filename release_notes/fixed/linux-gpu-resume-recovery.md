gpui_renderer_wgpu, gpui_platform_linux: Preserve deferred presentation after
surface validation failures and rebuild stale GPU state after Linux X11 resume
events instead of leaving the window transparent and input-blocking.
