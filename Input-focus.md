This page is dedicated to description of input focus management problems, findings and my vision of solutions, notes.

# Focus Handling Concepts

## Definitions
**Focused window** - window with titlebar of black color and white title text. _Focused window_ receives keyboard input.
In OpenStep focused window often referred as `key window`.

**Main menu** - only for GNUstep applications - separate window that represents vertically aligned menu items with 
titlebar and application name on it.

**Active application** - it's an application that has visible _focused window_. For GNUstep - application that has 
_main menu_ visible on screen.

Here I describe desired behavior of focus management part of Workspace Window Manager (WM).
1. If there's no application to focus - Workspace should grab focus - Workspace's _main menu_ should become visible.
2. If last application window was closed:
    - GNUstep: _main menu_ stays on screen, application is active;
    - Xlib: focus switches to previously active application.
3. If application opens window or attention panel - focus switches to currently focused window (main menu appears for 
GNUstep applications).

## Actions
There are several actions which either directly or indirectly trigger focus switch.

1. Window/panel opening (application start, windows creation, Open/Save dialogs, alert panels).
2. Window closing:
   - initiated by application (user selects menu item, use keyboard shortcuts);
   - initiated by WM (titlebbar "Close"/"Kill" button click);
   - GNUstep application deactivation: main menu, some panels.
2. Click on window decorations (title and resize bars).
3. Click inside window (contents managed by the application).
5. Double-click on application icon (in Dock or Icon Yard).
6. Switch between applications with 'Cmd-Tab' key equivalent.
7. Miniaturize/deminiaturize window (with mouse or keyboard).
8. Hide/unhide application (with mouse or keyboard).
9. Shade/unshade window (with mouse or keyboard).
10. Workspace switch.


## Anatomy of X11 application from WM's point of view

In X11 world it's normal to pass focus management functions to window manager. X11 applications are responsible for 
window creation/destroying and providing hints to window manager (as described in previous section) if particular 
window can receive input focus. When window appears on screen window manager starts managing window to perform its 
duties. When window is withdrawn from screen (UnmapNotify event), window manager stops management of this window 
(drops information about window meta data) with wUnmanageWindow() function call.

WM takes into account several Xlib windows:
- **group leader** - special window: not visible (withdrawn) on screen, with `XWMHints.window_group` set to window 
created with XCreateWindow();
- one or more windows with `XWMHints.window_group` set to _group leader_ window.

When Xlib application starts, WM register windows with `wManageWindow()` (window.c) function call. This function 
returns structure `WWindow`. During registering WM, among other, saves Xlib's ID of the window `Window client_win` 
and "group leader" into `Window main_window`. After `WWindow` structure was filled, WM can identify window's 
application by reading it's `main_window` field. That's simple. Set of WWindow is a linked list (every WWindow has a 
link next and previous WWindow).

In other words - application can exist if at least 2 windows were created: "group leader" and window with 
`XWMHints.window_group` set to "group leader" window ID. So "group leader" is a key search and identify windows which 
belongs to application.

Another meta information is created on application windows appearing: WApplication. This structure contains some useful 
information about application - main window ("group leader" again), application icon, last focused window, array of 
windows, last workspace application was active on, etc. Set of WApplication is also a linked list.

When one application's window closes (UnmapNotify), WWindow structure is removed from WApplicatiton and deleted. When 
application is destroyed (DestroyNotify) WApplication is deleted.

## GNUstep applications traits
### Main application menu
GNUstep applications are special because they have special window: main menu. When GNUstep application deactivates it 
hides main menu (and vice versa: main menu appears on screen when application becomes active). From window manager 
perspective main menu window becomes withdrawn from screen (unmapped). So window manager stops managing such windows. 
It can be a problem because minimal GNUstep application contains only main menu and application becomes invisible 
for WM on main menu withdrawal from screen. 

That's why I added `menu_win` field to WApplication structure and prevent deletion of main menu window's `WWindow`. 
This is important part of focus switch to GNUstep application. For example, Cmd-Tab switch panel basically uses 
WApplication information. When user makes selection, WM needs some application's window to switch focus to. 
For GNUstep applications it's main menu window at least.

### Custom focus handling
Unlike other applications every GNUstep application has its own focus management engine.
Roughly it works like this:
- if window loses focus (`FocusOut` event):
  - there is other window that belongs to this app - transfer focus to it;
  - otherwise focus goes to main menu;
  - if focused window doesn't belong to this app - app deactivates
- if window receives focus (`FocusIn` event, `WM_TAKE_FOCUS` protocol message):
  - if app is active - set focus to window;
  - if app is inactive - activates it (main menu becomes visible) and set focus to window.
  
<<<<<<< HEAD
Custom focus handling of GNUstep application should be treated specially by WM. 
For example, application activation generates extra events (MapNotify, FocusIn/FocusOut).
WM has its own window focus stack and should correctly respond to events when GNUstep application change focused window.

Let me illustrate the WM and GNUstep app interactions. 

Example 1: you have Firefox(X11) window focused and manually switch to Emacs(X11) clicking inside Emacs window.
WM:
- Firefox window marked as "unfocused" - titlebar becomes light gray.
- Input focus is set to Emacs window (`XSetInputFocus` in wSetFocusTo).
- Firefox window placed next to Emacs window in focus list order (wSetFocusTo).
- Emacs window becomes "focused" and titlebar becomes black (wWindowFocus).

Example 2: you have Firefox(X11) window focused and manually switch to TextEdit(GNUstep) clicking inside document window "UNTITLED.rtf".
WM:
- Firefox window marked as "unfocused" - titlebar becomes light gray (wSetFocusTo).
- Send `WM_TAKE_FOCUS` in wSetFocusTo.
- Firefox window placed next to TextEdit window in focus list order (wSetFocusTo).
TextEdit:
- TextEdit shows main menu (MapNotify, FocusIn events).
- TextEdit set input focus to document window, it becomes "focused" and titlebar becomes black (event.c, handleFocusIn()->wSetFocusTo()).

I hope you've noticed difference between examples. Also interesting things happen if after described steps user closes focused window (Emacs in Example 1 and TextEdit document window in Example 2).
In Example 1 WM switch focus to the next window in focus order list (Firefox). In Example 2 it's not happend, GNUstep switches focus to the last opened application's window - main menu. It's unnatural to WM for 2 reasons: main menu is not in focus list of WM (skip-window-list window) and next window in focus list is Firefox. Although during GNUstep application start main menu is mapped (appears) first and document window mapped next. During this actions window order is updated to this: Firefox->TextEdit menu->TextEdit document. If active application changes from Firefox to TextEdit the same updates happen (main menu mapped and thus focused, document window focused next by TextEdit).


Above examples should direct us to the simple conclusion: if WM asked to focus window of GNUstep application it should notify GNUstep application via `WM_TAKE_FOCUS` protocol message and handle consequent events as usual. 

## AutoLaunch
## Known problems
WM has focus order list(stack): last focused window. 
`WScreen->focused_window` holds current focused window (WWindow structure). 
Sometimes this value points to window that is not focused yet (XGetInputFocus).
When window is in shaded state WM set focus to titlebar.

GNUstep focus handling code triggers X11 events and mutiple extra focus switches may take place.

GNUstep app unhiding 

# Code
## GNUstep's part
Essential part of communicating with window manager resides in Sources/x11/XGServerEvent.m file of GUI backend 
(gnustep-back).
To make things work right, focus management should be intact at both sides: window manager and GNUstep application GUI 
backend.
### Process receiving of TakeFocus atom from Window Manager
`- (NSEvent *)_handleTakeFocusAtom:(XEvent)xEvent forContext:(NSGraphicsContext *)gcontext`
### Processing of ButtonPress event
Original version of GNUstep GUI backend sends only first click on appicon to WM. But double-click actions should be 
handled by WM too. I made modification to original GNUstep code to make things work.
```objectivec
  if (generic.flags.useWindowMakerIcons == 1)
    {
      /*
       * We must hand over control of our icon/miniwindow
       * to Window Maker.
       */
      if ((cWin->win_attrs.window_style
           & (NSMiniWindowMask | NSIconWindowMask)) != 0
          && eventType == NSLeftMouseDown /*&& clickCount == 1*/) <<< commented out
        {
          if (cWin->parent == None)
            break;
          xEvent.xbutton.window = cWin->parent;
          XUngrabPointer(dpy, CurrentTime);
          XSendEvent(dpy, cWin->parent, True, ButtonPressMask, &xEvent);
          XFlush(dpy);
          if (clickCount != 2)			<<< added
            break;
        }
    }
```

## Window Manager's part
### `WApplication` (application.h)
Every running application has WApplication instance. Application exists only if at least one window was mapped. 
GNUstep application exists until main application menu exists. If window was unmapped from screen WM unmanages 
this window (remove WWindow structure), window will be managed again upon receiving MapNotify event 
(WM/src/event.c, handleMapNotify()).

New WApplication structure holds GNUstep application main menu window. Thus WApplication instance must contain:
- `WAppIcon *app_icon` - appplication icon
- `WArray *windows` - list of windows (at least one) which belongs to application
- `WWindow *menu_win` - main application menu window for GNUstep application

It means:
- X11 application must contain at least `app_icon` and one element in `windows` arry.
- GNUstep application must contain at least `app_icon` and `menu_win`. For application without windows `windows` 
array must contain only one element - menu_win.

To service this purpose Workspace WM - unlike WindowMaker - doesn't unmanage `menu_win` when application 
deactivates - it's treated specially:
- On application start: menu window sends MapNotify, WM starts managing it. 
- On application deactivation (focus switch to other app, application hiding): menu window disappears 
from screen - UnmapNotify event occurs - but WM doesn't unmanage it.
- On application activation: GNUstep maps main menu window, MapRequest event is generated (instead of MapNotify). 
WM recognizes it as main menu window and calls wWindowMap() to proceed with menu window appearing on screen.


#### Other fields of `WApplication`
- `main_window` - this is the invisible window that identifies application as a group of windows. Also it's called as 
"group leader". Every WWindow and WAppIcon contains field `Window main_window`. That's how application icon, menu and 
windows/panels can be connected into single application.

- `main_window_desc` - generated WWindow structure for `main_window`. So `main_window` can be used as managed WWindow.

- `last_focused` - should be set to last window of application that has focus before FocusOut, hide, workspace switch 
events. Set in `wSetFocusTo()`.

- `last_workspace` - contains workspace number of last_focused window workspace. If, for exmaple, application has 2 
windows on different workspaces, double-click on appicon should: switch to workspace where last_focused window resides, 
set focus to that window (activate application). Set in `wSetFocusTo()`.


### New GNUstep application handling by Workspace WM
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

## Points of interest inside WM

There are several user actions which triggers focus switch:
1. Window opening (including application's start) or closing (including application).
   
   actions.c: `wSetFocusTo()`

   event.c: `handleMapRequest()`, `handleMapNotify()`, `handleUnmapNotify()`, `handleDestroyNotify()`
2. Click on window decorations (title and resize bars).
   
   actions.c: `wSetFocusTo()`
3. Click inside window (contents managed by the application).
   
   actions.c: `wSetFocusTo()`
5. Double-click on application icon (in Dock or Icon Yard).
   
   dock.c: `iconDblClick()`; appicon.c: `iconDblClick()`
6. Switch between applications with 'Cmd-Tab' key equivalent.

   switchpanel.c: `makeWindowListArray()` cycling.c: `StartWindozeCycle()`
7. Miniaturize/deminiaturize window (with mouse or keyboard).
8. Hide/unhide application (with mouse or keyboard).
9. Workspace switch.

   workspace.c: `wWorkspaceForceChange()`


# Actions teardown
1. Click on window decorations (title and resize bars).
   - handleButtonPress()          - event.c
     - *desc->handle_mousedown(); - event.c
       - titlebarMouseDown()      - window.c
         - wSetFocusTo()          - actions.c
           - wWindowFocus()       - window.c
           - wWindowUnfocus()     - window.c
         - wRaiseFrame()

2. Click inside window (contents managed by the application).
   - handleButtonPress()
     - *desc->handle_mousedown(); - event.c
       - frameMouseDown()         - window.c
         - wSetFocusTo()          - actions.c
           - wWindowFocus()       - window.c
           - wWindowUnfocus()     - window.c
         - wRaiseFrame()
   Click inside GNUstep window is not handled by WM.
   - handleMapRequest()           - event.c:632
     - wSetFocusTo()              - actions.c
       - wWindowFocus()           - window.c
       - wWindowUnfocus()         - window.c

3. Window/panel opening (application start, windows creation, Open/Save dialogs, alert panels).
   - handleMapRequest()           - event.c
     - wManageWindow              - window.c
       - wSetFocusTo()            - actions.c
         - wWindowFocus()         - window.c
         - wWindowUnfocus()       - window.c
       
4. Window/panel closing:
   - initiated by application (user selects menu item, use keyboard shortcuts);
   - initiated by WM (titlebbar "Close"/"Kill" button click);
   - GNUstep application deactivation: main menu, some panels.
5. Double-click on application icon (in Dock or Icon Yard).
6. Switch between applications with 'Cmd-Tab' key equivalent.
7. Miniaturize/deminiaturize window (with mouse or keyboard).
8. Hide/unhide application (with mouse or keyboard).
9. Shade/unshade window (with mouse or keyboard).
10. Workspace switch.
