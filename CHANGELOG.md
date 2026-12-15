<h1><p align=center>v0.5.0</p></h1>
Now your apps can share one running engine, so if you dont want to run your lightweight hotoe-notifications in a separate heavy webview process or write it into your main project's `index.html`, you can do `hotoe run --into app.myapp.lol`

<h3><p align=center>Wayland</p></h3>

Every app now runs in an &lt;iframe> with its own socket

<h3><p align=center>CLI</p></h3>

Added `hotoe run --into/-i [app_id]` to insert one app into another (saving resources for light applications)

<h3><p align=center>General</p></h3>
Below is the list of general problems/changes you might not appreciate and I don't guarantee I'll fix them soon

- A guest's external backend cannot use its own `*.ipc`, only the host's.
- `push()` reaches every app in the engine.
- A link click navigates the app's frame instead of being blocked.
- Touch input is untested and likely broken with several apps, as pointer switching relies on hover ("touch input" means only on touchscreen devices. Mouse is fine, i hope you get it)

<br><br><br><br>

<h1><p align=center>v0.4.0</p></h1>

0.4.0 brought a new backend to hotoe. It now works on Qt with chromium webview because the memory difference in some environments finally reached values too big to ignore _~300 Mib_ (chrome eats up less RAM, its faster, more reliable and modern).<br>
Also you can spot a few important bugfixes and a new convenient way of closing apps with `hotoe close` by application id

<h3><p align=center>Wayland</p></h3>

<sub>v2.0.0</sub><br>
**The engine moved from GTK4 + WebKitGTK to Qt6 + QtWebEngine (Chromium)**<br>

New system dependencies: `pyside6`, `qt6-webengine`, `layer-shell-qt`, `pyzmq`.

With debug enabled, DevTools open in Chromium at `http://127.0.0.1:9222`

<sub>bugfixes:</sub><br>
Removed the constant window redraw (previously was redrawing on every frame) and the 10 ms socket polling.<br>
`kill()` no longer freezes the interface (on slower hardware)

<h3><p align=center>CLI</p></h3>

Added `hotoe list` and `hotoe close <app_id>` (`-f` to force).

`<html>` attributes are no longer stripped, and the `rgba(0,0,0,0.01)` background style is no longer added.

`run.sh` no longer installs anything with `pip`, it only checks dependencies


The default app id no longer changes on every launch.

`pip` runs only if `pyzmq` is missing.

Old cached engine auto-updates (this will be a feature as long as backwards compatibility is still maintained)

<br><sub>for developers (me):</sub><br>
Added the `HOTOE_ENGINE_DIR` variable to run an unreleased engine version

<sub>bugfixes:</sub><br>
`fxAPI` is now injected only once, at the start of `<head>`, after `<meta charset="utf-8">` <br>
`receive {}` and `focus {}` are expanded only inside scripts.

<br><br><br><br>

<h1><p align=center>v0.3.0</p></h1>

A lot of work has gone into bug fixes in this release, and honestly, it should have been v0.1.0 instead of the original release.

It also brought some cool new features that drastically improved the DX in some projects.

The next version will introduce new concepts and completely reject the old philosophy with EWA rules

<h3><p align=center>Wayland</p></h3>

<sub>v1.2.0</sub><br>
_Input regions are now declared using HTML attributes instead of classes:_

```html
<mydiv sir></mydiv>
```
<br>

_Added the ability to set input regions manually:_

```js
SIRs({manual: [
    [0, 0, 200, 300],
    [200, 300, 500, 200],
    ...
]})
```
<br>

**Fixed IPC issues** when connecting an additional backend. Added new communication paths with JS.<br>
_Read about it more detailed in [Fluent-X.md](Fluent-X.md#connecting-additional-backend-to-hotoe)_

**Hhotkeys has been removed**. <br>
<sub>For global hotkeys, it is now recommended to create separate daemons and launch them using `exec(..., daemon=true)`. <br>
Alternatively, you can create separate CLI applications and install them on the user's computer using `write()`, then make them executable with `exec("chmod +x ...")`.</sub>

Added support for **complex input regions**, including complex `clip-path` shapes, rounded corners, and rotations. <br>

Input regions can now be disabled not only by removing the attribute, but also by setting `pointer-events: none`, `display: none`, or `visibility: hidden`, or by adding the `active="false"` attribute.

<h3><p align=center>CLI</p></h3>

Fixed an issue where repeated compilation caused recursion and increased the archive size. <br>
_(by adding `app.zip` to `ignore_names` during copying)_

Removed the SIR parser from the CLI. It has been replaced with built-in HTML mechanisms, which should be more reliable.

Added the `update` function to reinstall engine files after updating the CLI. Make sure to run it, or manually remove the old files from `~/.cache/hotoe`.

<br><br><br><br>

<h1><p align=center>v0.2.0</p></h1>

v0.2.0 was focused on improving DX without losing support of the old applications built with hotoe v0.1.0

In most cases, you will be able to just run `hotoe run` in your old project folder and get zero new errors

<h3><p align=center>Wayland</p></h3>

<sub>v1.1.0</sub><br>
<i>major part of the sugar syntax was replaced with pure JS</i>

now you can 

```js
setInterval(SIRs, 3000);
setTimeout(CLOSE, 200);
// etc
```

instead of wrapping it into another function

new constant added: `SIR = "hotoe-input-region-regulator-box"`

```js
myelement.classList.add(SIR); SIRs();
```
 
to dynamically make your elements interactive

<h3><p align=center>Parser</p></h3>

The `SIR` parser has been updated — you can now add it to elements that already have a class attribute set <br>
e.g.:
```html
<div class="container" SIR>              -> <div class="container hotoe-input-region-regulator-box">
<div class="container" SIR id="kotik">  -> <div class="container hotoe-input-region-regulator-box" id="kotik">
```
