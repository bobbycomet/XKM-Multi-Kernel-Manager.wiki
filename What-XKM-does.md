<html><head></head><body><h1>XKM Multi-Kernel Manager — Developer &amp; Power User Wiki</h1>
<blockquote>
<p><strong>Version:</strong> 2.1.0<br>
<strong>Repository:</strong> https://github.com/bobbycomet/XKM-Multi-Kernel-Manager<br>
<strong>Stack:</strong> Python 3.10+ · GTK4 · Adwaita · python-apt · pkexec</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#1-architecture-overview">Architecture Overview</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#2-startup-sequence--apt-silencing">Startup Sequence &amp; APT Silencing</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#3-package-classification-system">Package Classification System</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#4-gpu-detection--module-filtering">GPU Detection &amp; Module Filtering</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#5-data-model--kernelrow">Data Model — KernelRow</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#6-data-collection-pipeline">Data Collection Pipeline</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#7-ui-architecture">UI Architecture</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#8-filtered-models--search">Filtered Models &amp; Search</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#9-xanmod-flavor-system">XanMod Flavor System</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#10-mainline-grouped-view">Mainline Grouped View</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#11-package-operations">Package Operations</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#12-hold--unhold-system">Hold / Unhold System</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#13-dkms-rebuild-pipeline">DKMS Rebuild Pipeline</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#14-update-grub-safety-net">update-grub Safety Net</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#15-privilege-escalation--pkexec-tracking">Privilege Escalation &amp; pkexec Tracking</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#16-subprocess-streaming">Subprocess Streaming</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#17-logging-system">Logging System</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#18-auto-remove-logic">Auto-Remove Logic</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#19-repository-detection--auto-add">Repository Detection &amp; Auto-Add</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#20-in-app-update-checker">In-App Update Checker</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#21-configuration-system">Configuration System</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#22-version-comparison">Version Comparison</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#23-package-name-sanitization">Package Name Sanitization</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#24-threading-model">Threading Model</a></li>
<li><a href="https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#25-button-state-machine">Button State Machine</a></li>
</ol>
<hr>
<h2>1. Architecture Overview</h2>
<p>XKM is a single-file GTK4 application structured around three main classes:</p>
<pre><code>KernelManagerApp         (Adw.Application)
└── KernelManagerWindow  (Adw.ApplicationWindow)
    └── KernelManager    (plain class — all logic lives here)
</code></pre>
<p><code>KernelManagerApp</code> is a thin Adwaita application shell. <code>KernelManagerWindow</code> handles the window lifecycle: size persistence, color scheme, right-click suppression, and the startup hooks that trigger the first data load and update check. All real logic is delegated to <code>KernelManager</code>, which owns the data stores, builds the UI, executes subprocesses, and manages state.</p>
<p><code>KernelManager</code> is not a GObject subclass. It holds references to the window and acts as the controller in an informal MVC pattern — the <code>Gio.ListStore</code> instances are the model, the GTK widgets are the view, and <code>KernelManager</code> methods are the controller.</p>
<p>The <code>KernelManager</code> is wrapped in an <code>Adw.ToastOverlay</code> at construction time. The overlay becomes the window's root content widget, which is what allows toast notifications to float over the entire UI.</p>
<hr>
<h2>2. Startup Sequence &amp; APT Silencing</h2>
<p>Before any GTK imports, the script aggressively silences APT's stderr output. This is necessary because <code>python-apt</code> internally uses libapt-pkg, which emits warnings and progress text to file descriptor 2 even when not requested.</p>
<p>The silencing happens in two phases:</p>
<p><strong>Phase 1 — before <code>import apt</code>:</strong></p>
<pre><code class="language-python">_devnull = os.open("/dev/null", os.O_WRONLY)
_old_stderr = os.dup(2)
os.dup2(_devnull, 2)
# ... load libapt via ctypes, pre-configure it ...
import apt
import apt_pkg
os.dup2(_old_stderr, 2)  # restore
</code></pre>
<p>The real stderr fd is duplicated before the redirect and restored afterward. This is important because if stdout has also been redirected (e.g. when running from a launcher), blindly pointing fd 2 at fd 1 would be wrong.</p>
<p><strong>Phase 2 — <code>SilentCache</code>:</strong></p>
<p>A subclass of <code>apt.Cache</code> wraps the <code>__init__</code> call with the same fd-level redirect, protecting every subsequent cache open:</p>
<pre><code class="language-python">class SilentCache(apt.Cache):
    def __init__(self, *args, **kwargs):
        _null = os.open("/dev/null", os.O_WRONLY)
        _saved = os.dup(2)
        os.dup2(_null, 2)
        os.close(_null)
        try:
            super().__init__(*args, **kwargs)
        finally:
            os.dup2(_saved, 2)
            os.close(_saved)
apt.Cache = SilentCache  # monkey-patch globally
</code></pre>
<p>The <code>finally</code> block guarantees stderr is always restored, even if the cache constructor raises. After both phases, several environment variables are also set (<code>DEBIAN_FRONTEND=noninteractive</code>, <code>NEEDRESTART_MODE=l</code>, etc.) to prevent interactive prompts during apt subprocess calls.</p>
<hr>
<h2>3. Package Classification System</h2>
<p>Every package in the apt cache is classified before it enters any UI store. The classifier chain runs in this priority order:</p>
<h3><code>is_xanmod_name(name)</code></h3>
<p>XanMod ships two structurally different package name patterns that require two separate checks:</p>
<ul>
<li><strong>Meta/tracking packages</strong> — names start with <code>linux-xanmod</code>, <code>linux-image-xanmod</code>, <code>linux-headers-xanmod</code>, or <code>linux-modules-xanmod</code>. These follow conventional prefix matching.</li>
<li><strong>Versioned packages</strong> — the version number comes <em>first</em> in the name, so <code>linux-image-xanmod</code> is not a valid prefix. Instead, the check looks for names starting with <code>linux-image-</code> or <code>linux-headers-</code> that also contain <code>"xanmod"</code> anywhere in the string. Example: <code>linux-image-6.18.3-x64v3-xanmod1</code>.</li>
</ul>
<p>This dual-check is the fix for a subtle but critical bug where the entire XanMod list would appear empty: a single <code>startswith("linux-image-xanmod")</code> check misses all versioned packages.</p>
<h3><code>is_liquorix_name(name)</code></h3>
<p>Simple prefix check: <code>linux-image-liquorix-</code> or <code>linux-headers-liquorix-</code>.</p>
<h3><code>is_mainline_meta(name)</code></h3>
<p>Checks against a hardcoded set of known meta-package names (<code>linux-generic</code>, <code>linux-lowlatency</code>, <code>linux-virtual</code>, etc.) plus prefix patterns for HWE and OEM tracking packages. These packages have no version number in their name and are treated as a separate category in the UI.</p>
<h3><code>is_generic_kernel_name(name)</code></h3>
<p>Falls through after the above checks. Any package starting with <code>linux-image-</code>, <code>linux-headers-</code>, or <code>linux-modules-</code> that isn't XanMod or Liquorix is classified as a mainline/generic kernel package.</p>
<p>The classifier is guarded: <code>is_generic_kernel_name</code> explicitly returns <code>False</code> for XanMod and Liquorix names to prevent double-classification.</p>
<hr>
<h2>4. GPU Detection &amp; Module Filtering</h2>
<p>At module load time (before any window is created), <code>detect_gpus()</code> calls <code>lspci</code> and scans output lines containing <code>vga</code>, <code>3d</code>, or <code>display</code> for vendor strings:</p>
<pre><code class="language-python">GPU_VENDORS = detect_gpus()  # e.g. {"nvidia", "intel"}
</code></pre>
<p>The result is a module-level set used throughout the session. It is never re-run — GPU topology is assumed to be static for the duration of a single run.</p>
<p><code>gpu_relevant(pkg_name)</code> maps package name patterns to vendors and returns <code>False</code> if the package is for a GPU vendor not present in <code>GPU_VENDORS</code>:</p>

Pattern | Vendor Required
-- | --
linux-modules-nvidia, linux-modules-extra-nvidia, linux-modules-extra-gep | nvidia
linux-modules-amd | amd
linux-modules-intel | intel


<p>Each button's <code>set_sensitive()</code> receives <code>flag and not self.busy</code>:</p>
<pre><code>btn_install       ← can_install and not busy
btn_install_hold  ← can_install and not busy
btn_remove        ← can_remove and not busy
btn_hold          ← can_hold and not busy
btn_unhold        ← can_unhold and not busy
btn_refresh       ← not busy
btn_autorm        ← not busy
</code></pre>
<p>The active kernel is excluded from <code>can_remove</code> at the flag-computation level (<code>not row.is_active</code>). The explicit active-kernel check in <code>_remove_selected</code> is a belt-and-suspenders guard for edge cases (e.g. if <code>_update_buttons</code> is ever bypassed).</p>
<hr>
<p><em>This wiki reflects the XKM 2.1.0 source. For change history, see the <a href="https://github.com/bobbycomet/XKM-Multi-Kernel-Manager/releases">GitHub Releases</a> page.</em></p></body></html># XKM Multi-Kernel Manager — Developer & Power User Wiki

> **Version:** 2.1.0  
> **Repository:** https://github.com/bobbycomet/XKM-Multi-Kernel-Manager  
> **Stack:** Python 3.10+ · GTK4 · Adwaita · python-apt · pkexec

---

## Table of Contents

1. [[Architecture Overview](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#1-architecture-overview)](#1-architecture-overview)
2. [[Startup Sequence & APT Silencing](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#2-startup-sequence--apt-silencing)](#2-startup-sequence--apt-silencing)
3. [[Package Classification System](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#3-package-classification-system)](#3-package-classification-system)
4. [[GPU Detection & Module Filtering](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#4-gpu-detection--module-filtering)](#4-gpu-detection--module-filtering)
5. [[Data Model — KernelRow](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#5-data-model--kernelrow)](#5-data-model--kernelrow)
6. [[Data Collection Pipeline](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#6-data-collection-pipeline)](#6-data-collection-pipeline)
7. [[UI Architecture](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#7-ui-architecture)](#7-ui-architecture)
8. [[Filtered Models & Search](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#8-filtered-models--search)](#8-filtered-models--search)
9. [[XanMod Flavor System](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#9-xanmod-flavor-system)](#9-xanmod-flavor-system)
10. [[Mainline Grouped View](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#10-mainline-grouped-view)](#10-mainline-grouped-view)
11. [[Package Operations](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#11-package-operations)](#11-package-operations)
12. [[Hold / Unhold System](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#12-hold--unhold-system)](#12-hold--unhold-system)
13. [[DKMS Rebuild Pipeline](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#13-dkms-rebuild-pipeline)](#13-dkms-rebuild-pipeline)
14. [[update-grub Safety Net](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#14-update-grub-safety-net)](#14-update-grub-safety-net)
15. [[Privilege Escalation & pkexec Tracking](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#15-privilege-escalation--pkexec-tracking)](#15-privilege-escalation--pkexec-tracking)
16. [[Subprocess Streaming](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#16-subprocess-streaming)](#16-subprocess-streaming)
17. [[Logging System](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#17-logging-system)](#17-logging-system)
18. [[Auto-Remove Logic](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#18-auto-remove-logic)](#18-auto-remove-logic)
19. [[Repository Detection & Auto-Add](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#19-repository-detection--auto-add)](#19-repository-detection--auto-add)
20. [[In-App Update Checker](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#20-in-app-update-checker)](#20-in-app-update-checker)
21. [[Configuration System](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#21-configuration-system)](#21-configuration-system)
22. [[Version Comparison](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#22-version-comparison)](#22-version-comparison)
23. [[Package Name Sanitization](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#23-package-name-sanitization)](#23-package-name-sanitization)
24. [[Threading Model](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#24-threading-model)](#24-threading-model)
25. [[Button State Machine](https://claude.ai/chat/5361016d-b38a-48e3-b76c-a314039e552b#25-button-state-machine)](#25-button-state-machine)

---

## 1. Architecture Overview

XKM is a single-file GTK4 application structured around three main classes:

```
KernelManagerApp         (Adw.Application)
└── KernelManagerWindow  (Adw.ApplicationWindow)
    └── KernelManager    (plain class — all logic lives here)
```

`KernelManagerApp` is a thin Adwaita application shell. `KernelManagerWindow` handles the window lifecycle: size persistence, color scheme, right-click suppression, and the startup hooks that trigger the first data load and update check. All real logic is delegated to `KernelManager`, which owns the data stores, builds the UI, executes subprocesses, and manages state.

`KernelManager` is not a GObject subclass. It holds references to the window and acts as the controller in an informal MVC pattern — the `Gio.ListStore` instances are the model, the GTK widgets are the view, and `KernelManager` methods are the controller.

The `KernelManager` is wrapped in an `Adw.ToastOverlay` at construction time. The overlay becomes the window's root content widget, which is what allows toast notifications to float over the entire UI.

---

## 2. Startup Sequence & APT Silencing

Before any GTK imports, the script aggressively silences APT's stderr output. This is necessary because `python-apt` internally uses libapt-pkg, which emits warnings and progress text to file descriptor 2 even when not requested.

The silencing happens in two phases:

**Phase 1 — before `import apt`:**
```python
_devnull = os.open("/dev/null", os.O_WRONLY)
_old_stderr = os.dup(2)
os.dup2(_devnull, 2)
# ... load libapt via ctypes, pre-configure it ...
import apt
import apt_pkg
os.dup2(_old_stderr, 2)  # restore
```

The real stderr fd is duplicated before the redirect and restored afterward. This is important because if stdout has also been redirected (e.g. when running from a launcher), blindly pointing fd 2 at fd 1 would be wrong.

**Phase 2 — `SilentCache`:**

A subclass of `apt.Cache` wraps the `__init__` call with the same fd-level redirect, protecting every subsequent cache open:

```python
class SilentCache(apt.Cache):
    def __init__(self, *args, **kwargs):
        _null = os.open("/dev/null", os.O_WRONLY)
        _saved = os.dup(2)
        os.dup2(_null, 2)
        os.close(_null)
        try:
            super().__init__(*args, **kwargs)
        finally:
            os.dup2(_saved, 2)
            os.close(_saved)
apt.Cache = SilentCache  # monkey-patch globally
```

The `finally` block guarantees stderr is always restored, even if the cache constructor raises. After both phases, several environment variables are also set (`DEBIAN_FRONTEND=noninteractive`, `NEEDRESTART_MODE=l`, etc.) to prevent interactive prompts during apt subprocess calls.

---

## 3. Package Classification System

Every package in the apt cache is classified before it enters any UI store. The classifier chain runs in this priority order:

### `is_xanmod_name(name)`

XanMod ships two structurally different package name patterns that require two separate checks:

- **Meta/tracking packages** — names start with `linux-xanmod`, `linux-image-xanmod`, `linux-headers-xanmod`, or `linux-modules-xanmod`. These follow conventional prefix matching.
- **Versioned packages** — the version number comes *first* in the name, so `linux-image-xanmod` is not a valid prefix. Instead, the check looks for names starting with `linux-image-` or `linux-headers-` that also contain `"xanmod"` anywhere in the string. Example: `linux-image-6.18.3-x64v3-xanmod1`.

This dual-check is the fix for a subtle but critical bug where the entire XanMod list would appear empty: a single `startswith("linux-image-xanmod")` check misses all versioned packages.

### `is_liquorix_name(name)`

Simple prefix check: `linux-image-liquorix-` or `linux-headers-liquorix-`.

### `is_mainline_meta(name)`

Checks against a hardcoded set of known meta-package names (`linux-generic`, `linux-lowlatency`, `linux-virtual`, etc.) plus prefix patterns for HWE and OEM tracking packages. These packages have no version number in their name and are treated as a separate category in the UI.

### `is_generic_kernel_name(name)`

Falls through after the above checks. Any package starting with `linux-image-`, `linux-headers-`, or `linux-modules-` that isn't XanMod or Liquorix is classified as a mainline/generic kernel package.

The classifier is guarded: `is_generic_kernel_name` explicitly returns `False` for XanMod and Liquorix names to prevent double-classification.

---

## 4. GPU Detection & Module Filtering

At module load time (before any window is created), `detect_gpus()` calls `lspci` and scans output lines containing `vga`, `3d`, or `display` for vendor strings:

```python
GPU_VENDORS = detect_gpus()  # e.g. {"nvidia", "intel"}
```

The result is a module-level set used throughout the session. It is never re-run — GPU topology is assumed to be static for the duration of a single run.

`gpu_relevant(pkg_name)` maps package name patterns to vendors and returns `False` if the package is for a GPU vendor not present in `GPU_VENDORS`:

| Pattern | Vendor Required |
|---|---|
| `linux-modules-nvidia`, `linux-modules-extra-nvidia`, `linux-modules-extra-gep` | `nvidia` |
| `linux-modules-amd` | `amd` |
| `linux-modules-intel` | `intel` |

In the Mainline grouped view, GPU-irrelevant packages are rendered with a strikethrough and dimmed color, their checkboxes are `set_sensitive(False)`, and a warning badge appears in the group header. They are excluded from `_get_selected_packages()` results because their checkboxes cannot be activated.

In the header bar, a green badge shows detected GPU vendors (e.g. `NVIDIA + INTEL Detected`) so the user knows the filter is active.

---

## 5. Data Model — KernelRow

`KernelRow` is a `GObject.Object` subclass used as the item type for all `Gio.ListStore` instances. GObject properties are required (not plain Python attributes) because GTK's data-binding and filter machinery works through the GObject property system.

| Property | Type | Description |
|---|---|---|
| `name` | str | Package name (e.g. `linux-image-6.14.0-37-generic`) |
| `version` | str | apt candidate version string |
| `markup` | str | Pango markup for display (color-coded by status) |
| `size` | str | Human-readable installed size |
| `status` | str | One of: `Active`, `Held`, `Installed`, `Available` |
| `is_installed` | bool | Whether the package is currently installed |
| `is_active` | bool | Whether this is the currently running kernel |
| `is_held` | bool | Whether `apt-mark hold` is in effect |
| `is_selected` | bool | Whether the user has checked this row |
| `kver` | str | Numeric version extracted from package name (e.g. `6.14.0-37`) |
| `category` | str | Human-readable package category (Image, Headers, Modules, etc.) |
| `gpu_relevant` | bool | Whether this package is relevant for installed GPU hardware |
| `flavor` | str | XanMod CPU level (`v1`–`v4`, `edge`, `lts`, `rt`, `generic`) |

The `markup` property is pre-rendered at data collection time and stored directly on the row. This avoids recomputing formatting on every list render. Status is encoded in color:

- **Active** — green bold `[Active]` tag
- **Installed** — gray text, `[Installed]` tag
- **Available** — `#88cc88` green, `[Available]` tag
- **Held** — orange bold `[Held]` tag appended to any of the above

---

## 6. Data Collection Pipeline

Data collection runs on a background daemon thread to avoid blocking the UI. The pipeline is:

```
_reload_kernels_async()
  └── threading.Thread → _collect_kernels()
        └── GLib.idle_add → _on_kernels_loaded()
              └── _populate_models()
                    └── _rebuild_mainline_ui()
```

### `_collect_kernels()`

1. Opens (or re-opens) the apt cache via `_open_cache()`.
2. Calls `dpkg --get-selections` once to collect all held packages into a set — this is faster than querying apt per-package.
3. Iterates every package in the cache. For each package that passes the classifier chain:
   - Reads the candidate version, installed status, and installed size.
   - Determines `active` by checking if the candidate version string is contained in or is a prefix of `platform.uname().release`.
   - Determines `held` by set membership.
   - Calls `extract_kernel_version()`, `pkg_category()`, `gpu_relevant()`, and `xanmod_flavor()` as appropriate.
   - Builds the Pango markup string.
   - Appends a dict to the items list.
4. Sorts items: active first, then installed, then available; within each group, newest version first using `apt_pkg.version_compare`.

### `_populate_models()`

Clears all stores, then routes each item dict to the appropriate store or data structure:

- **XanMod** → `store_xanmod` (`Gio.ListStore`)
- **Liquorix** → `store_liquorix` (`Gio.ListStore`)
- **Mainline meta** → `store_meta` (`Gio.ListStore`)
- **Mainline versioned** → `_mainline_groups` (`dict[kver → list[KernelRow]]`)

The mainline versioned packages intentionally do not use a `ListStore`. They live in a plain Python dict keyed by the numeric kernel version string. This allows the grouped UI to sort, filter, and render them as collapsible cards without fighting GTK's list model API.

---

## 7. UI Architecture

The UI is constructed in `_build_ui()`, which calls four focused sub-builders in order:

```
_build_ui()
├── _build_header()       → Adw.HeaderBar (title, dark switch, GPU badge)
├── _build_toolbar()      → action buttons, spinner, pkexec warn bar
├── _build_search_bar()   → search entry (must exist before _build_stack)
└── _build_stack()
    ├── _build_xanmod_tab()    → flavor bar + list view
    ├── make_simple_listview() → Liquorix list view
    └── _build_mainline_tab()  → scrollable box rebuilt on each data load
└── _build_log_panel()    → status bar, Details revealer, log text view
```

The search entry is constructed before the stack because the XanMod and Liquorix filtered models connect to `self.search_entry` at construction time. Building the stack first would cause a `AttributeError`.

The tab stack uses `Gtk.StackTransitionType.SLIDE_LEFT_RIGHT` for transitions and a `Gtk.StackSwitcher` for tab labels. `vexpand=True` is set on the stack so it fills available vertical space.

---

## 8. Filtered Models & Search

### Liquorix and meta (simple text filter)

`_create_filtered_model(store)` wraps a `Gio.ListStore` in a `Gtk.FilterListModel` with a `Gtk.StringFilter`. The filter operates on the `markup` property of each row (lowercased). The search entry's `search-changed` signal updates the filter string directly.

### XanMod (compound filter)

`_create_xanmod_filtered_model()` uses a `Gtk.CustomFilter` instead of a `StringFilter` because it must combine two independent predicates:

1. Text search — the search entry query must appear in `row.markup.lower()`
2. Flavor filter — `row.flavor` must match `self._xanmod_flavor_filter` (unless it is `"any"`)

```python
def match_fn(row, user_data):  # two args required by Gtk.CustomFilter
    q = self.search_entry.get_text().lower()
    if q and q not in row.markup.lower():
        return False
    if self._xanmod_flavor_filter != "any":
        if row.flavor != self._xanmod_flavor_filter:
            return False
    return True
```

The `CustomFilter` object is stored as `self._xanmod_custom_filter`. Both the search entry's `search-changed` signal and the flavor dropdown's `notify::selected` signal call `custom.changed(Gtk.FilterChange.DIFFERENT)` to trigger a full re-evaluation. `DIFFERENT` tells GTK the result may have changed for any item (as opposed to `MORE_STRICT` or `LESS_STRICT` which allow optimizations).

### `_refilter_all()`

Called on every search entry change. For XanMod and Liquorix, it invalidates the respective `CustomFilter`/`StringFilter`. For Mainline, it calls `_rebuild_mainline_ui(query=...)` directly, since the mainline view is a dynamically rebuilt widget tree rather than a `FilterListModel`.

---

## 9. XanMod Flavor System

XanMod ships kernel builds optimized for specific x86-64 microarchitecture levels. The available flavors in display order are: `any`, `v1`, `v2`, `v3`, `v4`, `edge`, `lts`, `rt`.

### Flavor extraction — `xanmod_flavor(pkg_name)`

The function checks for flavor tokens in the package name, prioritizing the most specific (`x64v4` before `-v4`) to avoid false positives:

```
Token priority (highest → lowest):
x64v4, x64v3, x64v2, x64v1  → v4, v3, v2, v1
-edge, -lts, -rt             → edge, lts, rt
-v4, -v3, -v2, -v1          → v4, v3, v2, v1
(none matched)               → "generic"
```

Example mappings:
- `linux-xanmod-x64v3` → `v3`
- `linux-image-6.18.3-x64v3-xanmod1` → `v3`
- `linux-image-6.12.68-x64v2-xanmod1-lts` → `v2` (x64vN wins over -lts)
- `linux-image-6.1.0-rt-xanmod1` → `rt`
- `linux-xanmod` → `generic`

### Flavor UI

The flavor filter is a `Gtk.DropDown` backed by a `Gtk.StringList` of the flavor names. Selecting a flavor calls `_on_flavor_changed`, which updates `self._xanmod_flavor_filter` and invalidates the custom filter. Selecting `"any"` disables flavor filtering entirely.

A hint label below the dropdown shows `v1=baseline · v2=SSE4 · v3=AVX2 · v4=AVX-512 · edge=latest` as a quick reference.

---

## 10. Mainline Grouped View

Unlike XanMod and Liquorix, mainline packages are not backed by a `Gio.ListStore` + `Gtk.ListView`. Instead, `_rebuild_mainline_ui()` dynamically constructs a full GTK widget tree on every data load or search change.

### Why not a ListView?

Mainline kernel packages come in groups of 4–8 related packages sharing the same version number (image, headers, modules, modules-extra, modules-nvidia, etc.). Grouping these under collapsible version cards is natural for users but doesn't map cleanly to a flat `ListView`. A dynamically built `Gtk.Box` tree gives full control over the card layout.

### Structure of `_rebuild_mainline_ui()`

1. Clears all children from `self._mainline_box`.
2. Renders a **Meta / Tracking packages** card at the top (via `_build_meta_card()`), which shows packages like `linux-generic` and `linux-lowlatency` that have no version number in their name.
3. Sorts the version keys in `_mainline_groups` newest-first using `cmp_to_key` and `apt_pkg.version_compare`.
4. For each version, builds a `Gtk.Frame` card containing:
   - A **header button** (clickable to select/deselect the whole group) with a tri-state `Gtk.CheckButton` and a version label showing Active/Installed/Available status
   - A GPU warning badge if any packages are hidden due to GPU mismatch
   - Package rows grouped by category (`Image`, `Headers`, `Modules`, etc.) in a defined display order
   - Per-package checkboxes, name labels (with GPU-dimming markup), size, and status

### Tri-state group checkbox

Each group header has a `Gtk.CheckButton` that reflects the selection state of all eligible packages in the group:

- All selected → checked, not inconsistent
- None selected → unchecked, not inconsistent
- Mixed → unchecked, `set_inconsistent(True)` (renders a dash)

This state is updated by `_update_group_header_check()` after every individual checkbox toggle.

### Signal handler blocking

When the header button bulk-selects a group, it iterates all per-package checkboxes and calls `chk.set_active(...)`. To prevent each `set_active` from firing the individual `toggled` handler (which would redundantly re-evaluate the group state on every iteration), each checkbox stores its handler ID at connection time:

```python
chk._toggled_handler_id = chk.connect("toggled", _on_pkg_check)
```

The bulk-select loop then wraps each `set_active` with `handler_block` / `handler_unblock`:

```python
chk.handler_block(handler_id)
try:
    chk.set_active(row.is_selected)
finally:
    chk.handler_unblock(handler_id)
```

This prevents re-entrancy and spurious re-triggers on rapid clicks.

---

## 11. Package Operations

All package operations follow the same pattern:

1. Call `_get_selected_packages()` to collect and sanitize selected package names
2. Open the Details log panel, start a log session
3. Set busy state
4. Call `_stream_subprocess()` with the apt command and a completion callback
5. The callback resets busy state, shows a toast, runs follow-up tasks, reloads kernels

### Install (`_install_selected`)

```
pkexec apt install -y <packages>
  → DKMS rebuild for new kernel versions
    → Reboot dialog
```

Before the install, `_pre_modules` is captured — the set of directories currently in `/usr/lib/modules`. After install, DKMS compares against this snapshot to find newly installed kernel versions.

### Remove / Purge (`_remove_selected`)

The remove flow first checks if any selected package `is_active`. If so, it shows an error and returns — the running kernel is always protected.

The user is then asked to choose between **Remove** (keeps config files) and **Purge** (deletes config files) via an `Adw.MessageDialog`. The choice determines whether `apt remove -y` or `apt remove --purge -y` is used.

Notably, `--auto-remove` is deliberately **not** included. The concern is that `--auto-remove` can cascade to shared dependencies like `linux-firmware` or `linux-base` that other kernels still need, which is surprising and hard to undo. Users who want dependency cleanup can run `apt autoremove` manually.

After removal, `update-grub` runs automatically.

### Install + Hold (`_install_and_hold_selected`)

A two-phase atomic action:

```
pkexec apt install -y <packages>
  → (on success) pkexec apt-mark hold <packages>
    → toast confirmation
    → auto-remove (if enabled)
    → update-grub
    → DKMS rebuild
```

If the install succeeds but the hold fails, the user is shown an error with the manual recovery command (`sudo apt-mark hold <packages>`).

---

## 12. Hold / Unhold System

`apt-mark hold` prevents a package from being upgraded or removed by apt. This is a common request for XanMod users who want to pin a specific kernel version and prevent unattended-upgrades from replacing it.

### Hold detection at startup

Held packages are collected once per data load via:

```bash
dpkg --get-selections
```

Any line with a second field of `hold` adds the package name to a `held_pkgs` set. This is faster than querying apt per-package and captures all held packages in a single subprocess call.

The `is_held` flag is set on `KernelRow` and reflected in the status label and markup (orange `[Held]` tag). Held packages display status `"Held"` rather than `"Installed"`.

### Hold (`_hold_selected`)

Operates on packages where `only_installed=True`. Runs `pkexec apt-mark hold <packages>` and shows a toast on success.

### Unhold (`_unhold_selected`)

Same flow, runs `pkexec apt-mark unhold <packages>`.

### Hold protection in auto-remove

The auto-remove logic explicitly skips held packages:

```python
to_remove = [r.name for v in versions if v not in keep for r in versions[v]
             if not r.is_held]
```

A held package will never be removed by auto-remove regardless of how many kernels are installed.

---

## 13. DKMS Rebuild Pipeline

After every kernel install, `_dkms_for_new_kernels_then_reboot()` detects newly installed kernel module directories by comparing `/usr/lib/modules` contents against `_pre_modules` (the snapshot taken before install).

If new kernel versions are found, a shell script is assembled and executed via `pkexec bash -c <script>`. The script:

1. For each new kernel version, runs `dkms autoinstall -k "$kver"`
2. Queries `dkms status` after each autoinstall and checks each module's state
3. Modules with state `installed` or `built` are ✓ — all others emit a warning
4. Collects failures and produces a summary at the end
5. Exits with code 1 if any `dkms autoinstall` call failed

The script exits 0 only if all DKMS processing completed without errors.

### Failure handling

If the script exits non-zero, `_on_dkms_done` shows a dialog rather than silently proceeding:

> *"Some DKMS modules may not have built correctly. The new kernel was installed — you can still reboot, but some driver modules (e.g. NVIDIA) may not be available until DKMS is fixed."*

The user can choose to **Stay & Review Log** or **Reboot Anyway**. This is preferable to blocking the reboot entirely — the kernel itself is functional, only DKMS modules may be missing.

If the script exits 0, the normal reboot dialog is shown.

---

## 14. update-grub Safety Net

`_run_update_grub_silent()` runs `pkexec update-grub` after every install and remove operation. Kernel postinstall scripts normally run `update-grub` themselves, but this is an explicit safety net for cases where:

- Packages are removed manually rather than via their postremove scripts
- The user has a customised GRUB configuration that interferes with postinst hooks
- The install or remove was partial and postinst did not complete

The function accepts an optional `on_complete` callback. For remove operations, this is used to formally close the log session only *after* GRUB output has been captured, ensuring the full operation is represented in the log file:

```python
self._run_update_grub_silent(on_complete=self._end_log_session)
```

For install operations, `_run_update_grub_silent()` is called without a callback (the log session remains open for the subsequent DKMS rebuild).

---

## 15. Privilege Escalation & pkexec Tracking

All privileged operations use `pkexec` rather than `sudo`. `pkexec` is part of Polkit and provides a GUI authentication dialog, which is more appropriate for a graphical application.

### Failure tracking

Every subprocess call checks whether the command starts with `pkexec`. If the return code is non-zero, `_on_pkexec_fail()` increments a counter:

```python
self._pkexec_fail_count += 1
_THRESHOLD = 2
if self._pkexec_fail_count >= _THRESHOLD:
    self._pkexec_warn_bar.set_visible(True)
```

After 2 consecutive failures, a `Gtk.InfoBar` warning banner appears at the top of the window:

> *"⚠ Privilege escalation (pkexec) failed multiple times. Are you running as a non-privileged user without sudo rights?"*

A successful `pkexec` call resets the counter and hides the banner (`_on_pkexec_success`).

### Why 2 failures?

A single failure might just be the user cancelling the authentication dialog. Two consecutive failures suggests a systemic problem (no polkit agent running, user not in the sudoers group, running in an environment where pkexec is unavailable).

---

## 16. Subprocess Streaming

`_stream_subprocess(cmd, on_done)` runs a privileged command on a background thread and streams output to the log panel in real time:

```python
proc = subprocess.Popen(cmd, stdout=PIPE, stderr=STDOUT, text=True, bufsize=1)
for line in proc.stdout:
    combined.append(line)
    GLib.idle_add(self._append_log, line)  # marshal to main thread
rc = proc.wait()
```

`stderr=STDOUT` merges stderr into stdout so the log panel shows everything, including apt's progress messages.

`GLib.idle_add` is used to post log lines back to the GTK main thread. GTK widgets cannot be safely updated from non-main threads; `idle_add` queues a callback to run the next time the main loop is idle.

### apt exit code 100

`apt` exits with code 100 when it encounters unmet dependencies or a package not found — distinct from its normal non-zero exit codes. The streaming logic detects this and appends a clear diagnostic message to the log:

```
⚠  apt exited with code 100 — package not found or dependency conflict.
```

---

## 17. Logging System

Every install, remove, hold, unhold, and auto-remove operation creates a timestamped log file:

```
~/.config/xanmod-kernel-manager/logs/<prefix>_<YYYY-MM-DD_HH-MM-SS>.log
```

Prefixes: `install`, `install-hold`, `remove`, `purge`, `hold`, `unhold`, `autoremove-remove`, `autoremove-purge`, `liquorix-ppa`

### Log session lifecycle

```python
_start_log_session("prefix")  # opens file, writes header
# ... operation runs, _append_log() writes to both UI and file ...
_end_log_session()             # writes footer, closes file
```

`_append_log()` writes to both the in-app `Gtk.TextView` (with auto-scroll) and the open log file handle simultaneously. The file handle is flushed on every write so partial logs are always visible even if the process is interrupted.

The log panel is revealed by `self.btn_details` (a `Gtk.ToggleButton` controlling a `Gtk.Revealer`). It is automatically expanded at the start of any operation so the user sees progress without having to click.

---

## 18. Auto-Remove Logic

`_auto_remove_old_kernels()` implements kernel pruning that keeps the two most recent non-active installed versions and removes the rest.

### Version bucketing

All installed kernel rows (across all stores and mainline groups) are collected. They are grouped by `version` string:

```python
versions = {}
for row in installed_rows:
    versions.setdefault(row.version, []).append(row)
```

The `keep` set is determined by: always keep the active version, plus the two most-recently-installed non-active versions (sorted by `apt_pkg.version_compare`). Every version not in `keep` is added to `to_remove`.

Held packages are explicitly excluded from `to_remove` regardless of their version.

### Remove vs. Purge choice

As with manual removal, the user is presented with a dialog asking to **Remove** or **Purge**. Auto-remove does not silently purge.

If nothing qualifies for removal (because only 1–2 non-active kernels are installed, or all old versions are held), a toast reads `"Nothing to auto-remove."` rather than silently doing nothing.

---

## 19. Repository Detection & Auto-Add

On first window load, `_maybe_offer_add_repos()` runs once (guarded by `_repo_offer_shown`). It checks both repositories and presents a single dialog if either is missing.

### XanMod detection — `_xanmod_repo_present()`

Two-step check:
1. Both `/usr/share/keyrings/xanmod-archive-keyring.gpg` and `/etc/apt/sources.list.d/xanmod-kernel.list` exist
2. **Or** any file under `/etc/apt/sources.list.d/` or `/etc/apt/sources.list` contains `deb.xanmod.org`

### Liquorix detection — `_liquorix_repo_present()`

Three-step check:
1. Either of the known PPA source files exists (`damentz-liquorix.sources` or `damentz-liquorix.list`)
2. **Or** any apt source file mentions `damentz/liquorix` or `liquorix.net`
3. **Or** the apt cache contains any `linux-image-liquorix-` or `linux-headers-liquorix-` package (covers cases where the PPA was added through non-standard means)

### XanMod repo addition

```bash
pkexec bash -c "
  wget -qO - https://dl.xanmod.org/archive.key | gpg --dearmor -o /usr/share/keyrings/xanmod-archive-keyring.gpg
  echo 'deb [signed-by=...] http://deb.xanmod.org releases main' > /etc/apt/sources.list.d/xanmod-kernel.list
"
# → pkexec apt update -qq
# → _reload_kernels_async()
```

### Liquorix PPA addition

```bash
pkexec add-apt-repository -y ppa:damentz/liquorix
# → pkexec apt update -qq
# → _reload_kernels_async()
```

Both flows are chained: add → update → reload, so the kernel list immediately reflects the new packages.

---

## 20. In-App Update Checker

`_check_for_app_update()` runs 3 seconds after window realise (via `GLib.timeout_add_seconds(3, ...)`). It returns `False` so the one-shot timer does not repeat.

```python
req = urllib.request.Request(
    "https://api.github.com/repos/bobbycomet/XKM-Multi-Kernel-Manager/releases/latest",
    headers={"User-Agent": f"XKM-Multi-Kernel-Manager/{APP_VERSION}"},
)
with urllib.request.urlopen(req, timeout=8) as resp:
    data = json.loads(resp.read())
tag = data.get("tag_name", "").lstrip("v")
```

### Version comparison — `_version_newer(remote, local)`

Splits both version strings on `.` and `-`, extracts digit segments, and compares as tuples:

```python
def to_tuple(v):
    return tuple(int(x) for x in re.split(r"[.\-]", v) if x.isdigit())
```

`(2, 2, 0) > (2, 1, 0)` → update available.

### Update notification

If a newer version is found, an `Adw.Toast` is shown with `timeout=0` (persistent until dismissed) and an **Open** button that calls `xdg-open` on the GitHub release URL. Network errors are silently swallowed — no UI disruption if the check fails.

---

## 21. Configuration System

Config is stored as JSON at `~/.config/xanmod-kernel-manager/config.json`.

```json
{
  "dark_mode": true,
  "auto_remove_after_install": false,
  "auto_check_hours": 6,
  "win_size": [1080, 680]
}
```

`load_config()` and `save_config()` are module-level functions (not instance methods). They merge loaded values with `DEFAULT_CONFIG` so any missing keys are always populated with defaults, providing forward compatibility when new keys are added.

Config is saved in two places:
- `KernelManagerWindow._on_close` — window size and auto-remove checkbox state are written on close
- `KernelManager.on_mode_toggled` — dark/light mode is written immediately on toggle

The periodic auto-refresh interval (`auto_check_hours`) is read once at `KernelManager.__init__` and used to schedule `GLib.timeout_add_seconds`. Changing it in the config file requires a restart to take effect.

---

## 22. Version Comparison

All kernel version sorting uses `apt_pkg.version_compare(a, b)`, which implements the full Debian version comparison algorithm. This correctly handles epoch prefixes, tilde pre-release notation, and the `~` ordering rules.

A fallback to lexicographic comparison is provided in case `apt_pkg.version_compare` raises:

```python
def _version_cmp(self, a, b):
    try: return apt_pkg.version_compare(a or "0", b or "0")
    except: return (a > b) - (a < b)
```

This function is used in two places:

1. **Data collection** — sorting the raw items list (active/installed/available, then newest-first within each group)
2. **Mainline grouped view** — sorting version keys in `_mainline_groups` newest-first using `cmp_to_key`

---

## 23. Package Name Sanitization

Before any package name is passed to an apt subprocess, it is validated against the Debian package naming policy:

```python
_PKG_NAME_RE = re.compile(r'^[a-z0-9][a-z0-9+\-.]*$')

@classmethod
def _sanitize_pkg_name(cls, name: str) -> str:
    if not cls._PKG_NAME_RE.match(name):
        raise ValueError(f"Unsafe or invalid package name rejected: {name!r}")
    return name
```

Valid characters: lowercase letters, digits, `+`, `-`, `.`. Must start with a lowercase letter or digit.

Invalid names are collected into a `bad` list and shown in an error dialog before any apt command runs. The operation proceeds only with the valid names.

This guards against shell-injection-style attacks if a malformed package name ever ends up in the selection (e.g. through a corrupted apt cache entry). Since the names are passed as a Python list to `subprocess.Popen` rather than through a shell, injection is already structurally impossible — but the regex provides defense-in-depth and catches malformed names early.

Results are deduplicated using `list(dict.fromkeys(pkgs))` to preserve order while eliminating any duplicates that might arise from a package appearing in both a `ListStore` and `_mainline_groups`.

---

## 24. Threading Model

XKM uses a strict two-thread model:

- **Main thread** — GTK main loop, all widget updates
- **Worker threads** — apt cache access, subprocess streaming; one per operation

All cross-thread communication goes through `GLib.idle_add()`, which queues a callable to run on the main thread at the next idle opportunity. Worker threads never touch GTK widgets directly.

All worker threads are created with `daemon=True`, which means they do not prevent process exit if the main window is closed while an operation is running.

The `busy` flag (`self.busy`) is set on the main thread and checked in `_update_buttons()`. There is no mutex because all reads and writes happen on the main thread (workers only call `GLib.idle_add` to request state changes, they don't set `busy` directly).

Multiple concurrent operations are prevented structurally: all buttons are disabled while `busy=True` (see Section 25), so the user cannot start a second operation while one is running.

---

## 25. Button State Machine

`_update_buttons()` is called after every selection change, data load, and operation completion. It iterates all rows across all stores and the mainline groups dict to compute five independent capability flags:

| Flag | Condition |
|---|---|
| `can_install` | Any selected row is not installed |
| `can_remove` | Any selected row is installed and not active |
| `can_hold` | Any selected row is installed and not held |
| `can_unhold` | Any selected row is installed and held |

Each button's `set_sensitive()` receives `flag and not self.busy`:

```
btn_install       ← can_install and not busy
btn_install_hold  ← can_install and not busy
btn_remove        ← can_remove and not busy
btn_hold          ← can_hold and not busy
btn_unhold        ← can_unhold and not busy
btn_refresh       ← not busy
btn_autorm        ← not busy
```

The active kernel is excluded from `can_remove` at the flag-computation level (`not row.is_active`). The explicit active-kernel check in `_remove_selected` is a belt-and-suspenders guard for edge cases (e.g. if `_update_buttons` is ever bypassed).

---

*This wiki reflects the XKM 2.1.0 source. For change history, see the [[GitHub Releases](https://github.com/bobbycomet/XKM-Multi-Kernel-Manager/releases)](https://github.com/bobbycomet/XKM-Multi-Kernel-Manager/releases) page.*