This page is dedicated to description of input focus management problems and my solutions.

### Point of interest:
##### WM
- actions.c: wSetFocusTo() - set focus to particular window;
- event.c: handleMapRequest(), handleMapNotify(), handleUnmapNotify(), handleDestroyNotify()
- application.c
##### GNUstep GUI backend (gnustep-back):
- Sources/x11/XGServerEvent.m:

### New GNUstep application handling by WM

On application start wApplicationCreate() is called:
- creates wapp->windows array
- adds `wwin` to this array
- saved `wwin` to `wapp->menu_win` if it's main menu (normally it is)

When new window opens (MapRequest/MapNotify, event.c) wApplicationAdd() is called:
- adds `wwin` into `wapp->windows` array
- `wapp->refcount++`

When window is closed (UnmapNotify, event.c) and window is not main menu `wApplicationRemoveWindow()` is called:
- removes `wwin` from `wapp->windows` array
- `wapp->refcount--`
                                                                                                                                                                                                         
When application quits (DestroyNotify, event.c):
- several calls to `wApplicationRemoveWindow()` is performed
- `wApplicationDestroy()` is called:
  - `wUnmanageWindow()` for `wapp->menu_win` is called
  - `wapp->windows` array destroyed
  - `wapp->refcount--`
  - `wapp` is freed