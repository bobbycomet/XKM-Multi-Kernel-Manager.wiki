<html><head></head><body><h1>XKM Multi-Kernel Manager: Wiki</h1>
<h2>Overview</h2>
<p>XKM is a PyQt6 graphical frontend for managing Linux kernels on Ubuntu-based systems. It wraps the system's <code>apt</code> package manager and <code>dpkg</code> tooling into a unified interface, letting users browse, install, remove, hold, and manage kernels across three families: XanMod, Liquorix, and standard mainline/Ubuntu kernels, without writing any terminal commands.</p>
<p>The application is a single Python 3 script. It uses the <code>python-apt</code> bindings to read the local package cache directly (no subprocess for reads), and routes every privileged write operation, installs, removals, holds, repository additions, DKMS builds, and grub updates, through a single dedicated helper binary, <code>/usr/lib/xkm/xkm-helper</code>, invoked via <code>pkexec</code>.</p>
<hr>
<h2>Dependencies</h2>
<p>XKM requires a small set of system packages, all available in the standard Ubuntu repositories.
On a typical Ubuntu desktop, most of these are already installed, but on minimal/server installs you may need to install some manually.</p>
<h3>Required packages</h3>
<ul>
<li><code>python3</code>: the runtime (Python 3.10 or newer)</li>
<li><code>python3-apt</code>: Python bindings for the apt package library (used to read the package cache)</li>
<li><code>python3-pyqt6</code>: PyQt6 bindings, used for the entire user interface</li>
<li><code>policykit-1</code>: provides <code>pkexec</code> for privilege escalation, and the polkit authentication agent that prompts for a password
<em>(installed by default on all desktop Ubuntu flavors, but not guaranteed running on minimal window manager setups)</em></li>
</ul>
<h3>Install all dependencies in one command</h3>
<pre><code class="language-bash">sudo apt update &amp;&amp; sudo apt install \
    python3 \
    python3-apt \
    python3-pyqt6 \
    policykit-1
</code></pre>

Distro / Base | Version | Status | Notes
-- | -- | -- | --
Ubuntu | 22.04 LTS (Jammy) | Supported | All packages available
Ubuntu | 24.04 LTS (Noble) | Supported | All packages available
Ubuntu | 24.10 / 25.04 | Supported | ,
Linux Mint | 21.x | Supported | Based on Ubuntu 22.04
Linux Mint | 22.x | Supported | Based on Ubuntu 24.04
Pop!_OS | 22.04 / 24.04 | Supported | ,
Kubuntu / Xubuntu / Lubuntu | 22.04 or newer | Supported | ,
elementary OS | 7.x | Should work | Based on Ubuntu 22.04
Ubuntu | 20.04 LTS (Focal) | Not supported | Ships Python 3.8, below the 3.10 minimum; the earlier libadwaita restriction no longer applies since 3.0.0 dropped GTK4/libadwaita entirely


<hr>
<h2>Architecture</h2>
<p>XKM is structured around three layers:</p>
<p><strong>Data layer</strong>: the <code>apt</code> cache is opened via <code>python-apt</code> bindings inside a background thread. Packages are iterated, classified, and assembled into plain Python dicts. No direct subprocess calls are made for reading.</p>
<p><strong>Model layer</strong>: classified packages are converted into plain Python row objects and held in per-family lists, one each for XanMod, Liquorix, and meta-packages, feeding the list views used on those tabs. Mainline versioned packages don't use a flat list; they live in a dict keyed by kernel version string (<code>_mainline_groups</code>), which drives the grouped card UI.</p>
<p><strong>View layer</strong>: the UI is built with PyQt6. XanMod and Liquorix use a list view backed by a filterable model. The Mainline tab is built as a manually constructed scrollable container of collapsible cards, rebuilt on demand using a chunked scheduler (<code>QTimer.singleShot(0, ...)</code>) to avoid freezing the interface.</p>
<p>Background threads never touch the UI directly. Results are marshaled back onto the main thread through a small dispatch helper (<code>self._dispatch.call(...)</code>), which is the PyQt6 equivalent of what <code>GLib.idle_add</code> did in earlier releases.</p>
<hr>
<h2>Startup &amp; Initialization</h2>
<p>When the main window is created, XKM immediately kicks off a background thread to load the package cache. While that runs, a "Loading package cache…" placeholder is shown in the Mainline tab so the interface is never blank or unresponsive.</p>
<p>A separate background thread also runs a CPU capability check at startup (new in 3.0.0); see "XanMod Flavors" below for how this feeds into flavor suggestions.</p>
<p>A few seconds after the window appears, another background thread checks GitHub for a newer version of XKM. This is fire-and-forget: if it fails (no network, API down), it silently does nothing.</p>
<p>The periodic auto-refresh timer is also set up at this point, configured by the <code>auto_check_hours</code> config value. It calls <code>_reload_kernels_async</code> on a repeating schedule to keep the package list fresh.</p>
<hr>
<h2>The Package Cache</h2>
<p>XKM reads the system's apt package database directly using the <code>python-apt</code> library rather than shelling out to <code>apt list</code> or similar. This is significantly faster and avoids parsing human-readable text output.</p>
<p>The cache is opened via a custom <code>SilentCache</code> subclass that suppresses the stderr noise apt normally emits during cache initialization. It does this by temporarily redirecting file descriptor 2 to <code>/dev/null</code> for the duration of the <code>apt.Cache.__init__</code> call, then restoring the real stderr afterward. This is done at the file descriptor level (not just <code>sys.stderr</code>) because some of apt's output comes from native C code that bypasses Python's I/O layer entirely.</p>
<p><code>apt_pkg</code> configuration is also set early in the startup sequence to enforce quiet mode and non-interactive behavior globally, preventing any apt subprocess from trying to prompt the user.</p>
<p>When the cache needs to be refreshed after an install or remove operation, <code>cache.open(None)</code> is called on the existing cache object rather than constructing a new one. This re-reads the database from disk and picks up any changes made by the completed operation.</p>
<h3>Kernel availability is read live, not maintained locally</h3>
<p>XKM does not keep its own list of "known" kernels. Every kernel it shows comes directly from what's currently in the apt cache metadata for the XanMod, Liquorix, and mainline repositories. If a specific build, for example a XanMod <code>6.12.74-x64v3</code> package, is phased out or pulled by the upstream maintainers, the next cache refresh simply won't find it anymore, and it disappears from XKM. This is expected behavior, not a bug: XKM can only display what the maintainers are currently publishing, and has no way to reach past that.</p>
<hr>
<h2>Kernel Classification</h2>
<p>Every package in the cache is passed through a set of classification functions before any UI is built. These functions are pure string operations and run entirely in the background thread.</p>
<p><strong><code>is_xanmod_name(name)</code></strong> checks for two forms of XanMod packages. Meta-packages (like <code>linux-xanmod-x64v3</code> or <code>linux-xanmod-edge</code>) start with known prefixes. Versioned packages (like <code>linux-image-6.18.3-x64v3-xanmod1</code>) start with <code>linux-image-</code> or <code>linux-headers-</code> and contain <code>xanmod</code> anywhere in the name. Both forms must be handled because the XanMod repository ships them differently.</p>
<p><strong><code>is_liquorix_name(name)</code></strong> checks for the <code>linux-image-liquorix-</code> and <code>linux-headers-liquorix-</code> prefixes, which are consistent across all Liquorix packages.</p>
<p><strong><code>is_generic_kernel_name(name)</code></strong> matches standard Ubuntu/mainline packages starting with <code>linux-image-</code>, <code>linux-headers-</code>, <code>linux-modules-</code>, and a few variant prefixes like <code>linux-image-unsigned-</code> and <code>linux-image-oem-</code>. Any package that matches XanMod or Liquorix is excluded first, so there's no overlap.</p>
<p><strong><code>is_mainline_meta(name)</code></strong> identifies metapackages like <code>linux-generic</code> and <code>linux-lowlatency</code>, packages that track a kernel flavour without embedding a version number in the name. These are treated separately from versioned packages because they behave differently: installing one will always pull in the latest kernel, they're never grouped by version number, and, unlike a XanMod kernel's bundled dependencies, XKM does not auto-select them; the user has to check the specific meta-package they want manually.</p>
<p><strong><code>extract_kernel_version(name)</code></strong> pulls the numeric version string out of a package name using a compiled regex. For example, <code>linux-image-6.14.0-37-generic</code> yields <code>6.14.0-37</code>. This version string is the grouping key for the Mainline tab's card view.</p>
<p><strong><code>pkg_category(name)</code></strong> assigns a human-readable category label (Image, Headers, Modules, Modules Extra, etc.) used to sort packages within a version card.</p>
<hr>
<h2>The Three Kernel Families</h2>
<p><strong>XanMod</strong> kernels are built with aggressive compiler optimizations and patches aimed at desktop responsiveness and throughput. They come in CPU-specific builds (v1 through v4) and specialized variants like <code>edge</code> (latest upstream) and <code>lts</code> (long-term support). XanMod packages come from a third-party apt repository at <code>deb.xanmod.org</code> and require a separate signing key and source file.</p>
<p><strong>Liquorix</strong> kernels focus on low-latency performance, particularly for audio work and gaming. They use a tuned scheduler configuration and are distributed via a Launchpad PPA (<code>ppa:damentz/liquorix</code>). Liquorix only ships two packages per release, an image and a headers package, making it simpler than XanMod in terms of package count.</p>
<p><strong>Mainline</strong> kernels are the standard Ubuntu-provided kernels. Each kernel version ships multiple packages: the kernel image itself, headers for building external modules, and various <code>linux-modules-*</code> packages that contain drivers. Some versions also ship unsigned variants (<code>linux-image-unsigned-</code>) and GPU-specific module packages for NVIDIA. All of these are grouped together under a single version card in the UI, and a separate variant selector (see "The Mainline Grouped View" below) lets the user narrow that grouping down by build type.</p>
<hr>
<h2>XanMod Flavors</h2>
<p>XanMod's CPU-level builds are called flavors. XKM extracts the flavor from a package name by scanning for specific tokens:</p>
<ul>
<li><code>x64v4</code>, <code>x64v3</code>, <code>x64v2</code>, <code>x64v1</code>: CPU optimization level embedded in the package name</li>
<li><code>-edge</code>, <code>-lts</code>, <code>-rt</code>: variant suffixes</li>
<li><code>-v4</code>, <code>-v3</code>, <code>-v2</code>, <code>-v1</code>: alternative form used in some meta-package names</li>
</ul>
<p>The tokens are checked in order from most specific to least specific. For example, <code>x64v3</code> is checked before <code>-v3</code> so that a package containing <code>x64v3</code> doesn't accidentally match the shorter pattern and get misclassified.</p>
<p>Packages that contain <code>xanmod</code> but none of the above tokens are labeled <code>generic</code>.</p>
<h3>CPU detection (new in 3.0.0)</h3>
<p>At startup, XKM reads the CPU's supported instruction set extensions (checking for SSE4, AVX2, and AVX-512 support) and uses that to pre-select the best matching XanMod flavor as the default filter, so most users never have to think about v1 through v4 at all. The dropdown still allows a manual override for anyone who wants a different build regardless of what their CPU supports.</p>
<p>The flavor filter dropdown on the XanMod tab is backed by a custom filter model rather than a plain text filter, because it needs to check two things at once: the text search query and the selected flavor. A single-property text filter can't express both conditions, so XKM's filter evaluates each row against both and only keeps the ones that pass both checks.</p>
<hr>
<h2>GPU Detection &amp; Package Filtering</h2>
<p>At startup, XKM runs <code>lspci</code> and scans the output for GPU-related lines (VGA, 3D, Display controllers). It builds a set of detected vendors: <code>nvidia</code>, <code>amd</code>, <code>intel</code>.</p>
<p>This set is then used to filter Mainline packages. Packages matching patterns like <code>linux-modules-nvidia-*</code>, <code>linux-modules-amd-*</code>, and <code>linux-modules-intel-*</code> are marked as GPU-relevant only if the corresponding vendor was detected. If no NVIDIA GPU is found, all <code>linux-modules-nvidia-*</code> packages still appear in the UI but are visually dimmed, struck through, and have their checkboxes disabled so they can't be accidentally selected and installed.</p>
<p>This prevents a common mistake where users install GPU driver modules for hardware they don't have, which can cause module signing issues or bloat.</p>
<hr>
<h2>The Mainline Grouped View</h2>
<p>Unlike XanMod and Liquorix, which use a standard list view with a filterable model, the Mainline tab is built manually as a scrollable vertical container of cards. Each card represents one kernel version and contains all of that version's packages grouped by category.</p>
<p>This approach was chosen because a standard list view is designed for flat, homogeneous rows, and the grouped card layout, with collapsible headers, tri-state checkboxes, and per-category sub-labels, doesn't map naturally onto it. The trade-off is that the card view must be rebuilt from scratch whenever the data or search query changes.</p>
<p>To prevent this rebuild from freezing the UI, it uses a chunked scheduling approach. The rebuild function computes a list of "chunks", one callable per card, and then dispatches them one at a time via <code>QTimer.singleShot(0, ...)</code>. Each scheduled chunk returns control to the Qt event loop before the next one runs, so the interface stays responsive while potentially dozens of cards are being constructed.</p>
<p>A <code>_rebuild_generation</code> counter is incremented every time a new rebuild is triggered. Each dispatched chunk checks whether its generation still matches the current one before doing any work. If a newer rebuild has been triggered (e.g. the user typed another character in the search box), all in-flight chunks from the previous rebuild abort immediately without touching the UI.</p>
<h3>Meta-packages still require manual selection</h3>
<p>Because meta/tracking packages (<code>linux-generic</code>, <code>linux-lowlatency</code>, and so on) are grouped onto the same card as their version's other packages, XKM does not auto-select them the way it does the dependency set for a XanMod kernel choice. If you want a specific meta-package installed alongside a kernel version, you need to check it yourself.</p>
<h3>Variant select button (new in 3.0.0)</h3>
<p>A new selector on the Mainline tab lets you filter cards by build type, generic, low-latency, OEM, and so on, so you can jump straight to the variant you actually run instead of scrolling through every version card looking for it.</p>
<hr>
<h2>Installing Kernels</h2>
<p>Installation runs as a background thread that streams the output of <code>pkexec /usr/lib/xkm/xkm-helper install &lt;packages&gt;</code> line by line, appending each line to the log view in real time. This means the user can watch the download and installation progress as it happens.</p>
<p>Package names are validated against a strict regex (<code>[a-z0-9][a-z0-9+.-]*</code>) before being passed to the install command. This is a safety measure: if a malformed or unexpected package name somehow ends up in the selection (due to a bug or a corrupt cache), it's rejected before it can be passed to a privileged process. The same validation pattern is independently re-applied inside <code>xkm-helper</code> itself, so the GUI-side check is a convenience, not the actual security boundary; see "Privilege Escalation" below.</p>
<p>After installation completes, XKM automatically:</p>
<ol>
<li>Runs <code>update-grub</code> (via the helper's <code>update-grub</code> subcommand) to register the new kernel with the bootloader</li>
<li>Checks for new directories under <code>/usr/lib/modules/</code> to find the freshly installed kernel version</li>
<li>Hands any newly found kernel versions to the helper's <code>dkms-autoinstall</code> subcommand to rebuild third-party kernel modules</li>
<li>Prompts the user to reboot</li>
</ol>
<p>If the <strong>Auto-remove after install</strong> checkbox is ticked, <code>_auto_remove_old_kernels</code> is also called immediately after installation finishes.</p>
<hr>
<h2>Install + Hold</h2>
<p>The Install + Hold action is a two-step sequence: <code>pkexec /usr/lib/xkm/xkm-helper install &lt;packages&gt;</code>, followed by <code>pkexec /usr/lib/xkm/xkm-helper hold &lt;packages&gt;</code>. If the install fails, the hold step is skipped entirely. If the hold step fails after a successful install, the user is shown an error with the manual command needed to apply the hold themselves.</p>
<p>Held packages are excluded from <code>apt upgrade</code> and <code>apt dist-upgrade</code> automatically. They won't be upgraded, downgraded, or removed by apt unless the hold is explicitly released first. This makes Install + Hold the recommended approach when pinning a specific XanMod version for long-term stability.</p>
<hr>
<h2>Removing Kernels</h2>
<p>Before any removal begins, XKM checks whether any of the selected packages belong to the currently running kernel. If they do, the operation is blocked with an error dialog. Removing the active kernel would make the system unbootable on next restart.</p>
<p>The user is then asked to choose between <strong>Remove</strong> and <strong>Purge</strong>. Remove uninstalls the packages but leaves configuration files on disk. Purge removes everything including config files. Both map to the same helper subcommand, <code>pkexec /usr/lib/xkm/xkm-helper remove [--purge] &lt;packages&gt;</code>.</p>
<p>XKM deliberately does not use <code>--auto-remove</code> with either option. While <code>--auto-remove</code> would clean up dependencies automatically, it can cascade to removing shared packages like <code>linux-firmware</code> or <code>linux-base</code> that other installed kernels still depend on, which is difficult to undo. Users who want dependency cleanup can run <code>apt autoremove</code> manually afterward.</p>
<p>After a successful removal, <code>update-grub</code> runs automatically (again via the helper) to remove the deleted kernel from the bootloader menu.</p>
<hr>
<h2>Holding &amp; Unholding Kernels</h2>
<p>Held packages are detected at data-load time by running <code>dpkg --get-selections</code> directly (a read-only call, no privilege escalation needed) and collecting all packages with a <code>hold</code> status. This is done once per data load in a single subprocess call rather than querying each package individually, which would be significantly slower for large package lists.</p>
<p>Held packages display an orange <strong>[Held]</strong> badge in the UI. Their status field reads "Held" rather than "Installed".</p>
<p>The Hold and Unhold buttons call <code>pkexec /usr/lib/xkm/xkm-helper hold &lt;packages&gt;</code> and <code>pkexec /usr/lib/xkm/xkm-helper unhold &lt;packages&gt;</code> respectively, then reload the package list so the badges update to reflect the new state.</p>
<p>Auto-remove explicitly skips held packages. A held kernel will never be touched by the auto-remove logic regardless of its age or version.</p>
<hr>
<h2>Auto-Remove</h2>
<p>Auto-remove identifies old installed kernels and offers to remove them. The logic works as follows:</p>
<ol>
<li>Collect all installed kernel rows across all families and groups</li>
<li>Group them by version string</li>
<li>Sort versions newest-first using <code>apt_pkg.version_compare</code></li>
<li>Build a "keep" set containing: the currently active kernel version, and the two most recent versions</li>
<li>Everything outside the keep set that isn't held is a candidate for removal</li>
</ol>
<p>The user is shown a count of candidate packages and asked whether to Remove or Purge, using the same dialog and the same underlying helper subcommand as manual removal.</p>
<hr>
<h2>DKMS Handling</h2>
<p>DKMS (Dynamic Kernel Module Support) is a framework that automatically recompiles out-of-tree kernel modules (like NVIDIA proprietary drivers) when a new kernel is installed. XKM triggers DKMS rebuilds automatically after any installation that adds new kernel module directories.</p>
<p>The process:</p>
<ol>
<li>Before installation, XKM snapshots the contents of <code>/usr/lib/modules/</code></li>
<li>After installation, it compares the directory listing to find newly added kernel versions</li>
<li>It hands the full list of new kernel versions to a single <code>pkexec /usr/lib/xkm/xkm-helper dkms-autoinstall &lt;version...&gt;</code> call</li>
<li>The autoinstall-then-verify logic now lives entirely inside that helper subcommand: for each kernel version it runs <code>dkms autoinstall -k &lt;version&gt;</code>, then queries <code>dkms status</code> afterward to verify each module built successfully, and reports back a combined summary</li>
<li>Any modules in a state other than <code>installed</code> or <code>built</code> are flagged in a warning summary in that report</li>
</ol>
<p>Kernel version strings passed to this subcommand are validated against a fixed pattern on both the GUI side and, authoritatively, inside the helper itself.</p>
<p>If DKMS reports failures, the user is shown a warning dialog explaining that the kernel was installed successfully but some driver modules may not work. They can choose to stay and review the log or reboot anyway.</p>
<p>The currently running kernel is excluded from DKMS processing; it's already built and running, so rebuilding it would be wasteful and potentially disruptive.</p>
<hr>
<h2>Bootloader Updates</h2>
<p><code>update-grub</code> is run automatically after both installs and removals, via <code>pkexec /usr/lib/xkm/xkm-helper update-grub</code> (this subcommand takes no arguments). While the kernel package's own post-install/post-remove scripts normally handle this, running it explicitly acts as a safety net for cases where those scripts fail silently or where the user has a non-standard GRUB configuration.</p>
<p><code>update-grub</code> output is streamed into the current log session so the user can see what GRUB detected and registered. After removal, the grub update runs before the log session is formally closed, so all output lands in the same log file.</p>
<hr>
<h2>Repository Management</h2>
<p>On first launch, XKM checks whether the XanMod and Liquorix repositories are present on the system. For XanMod, it looks for the source file at <code>/etc/apt/sources.list.d/xanmod-kernel.list</code> and the keyring at <code>/usr/share/keyrings/xanmod-archive-keyring.gpg</code>, and also scans all source files for the <code>deb.xanmod.org</code> domain as a fallback. For Liquorix, it checks for the known PPA source files and also scans sources for <code>damentz/liquorix</code> and <code>liquorix.net</code>. All of this detection is read-only and needs no privilege escalation.</p>
<p>If either repository is missing, a dialog appears offering to add them. This check only runs once per session; a flag is set after the first check so the dialog doesn't reappear if the user dismisses it and navigates away.</p>
<p><strong>Adding XanMod</strong> now runs as a single <code>pkexec /usr/lib/xkm/xkm-helper add-repo-xanmod</code> call. Inside the helper, that subcommand creates the keyrings directory if needed, downloads and dearmors the GPG key, writes the source list entry, and runs an apt cache update, all in one privileged invocation so the user is only prompted for a password once.</p>
<p><strong>Adding Liquorix</strong> runs as a single <code>pkexec /usr/lib/xkm/xkm-helper add-repo-liquorix</code> call, which runs <code>add-apt-repository -y ppa:damentz/liquorix</code> followed by an apt cache update. This relies on <code>add-apt-repository</code> being available, which it is on all standard Ubuntu desktop installations.</p>
<p>After either repository is added, the package list is reloaded so the newly available kernels appear immediately.</p>
<hr>
<h2>Privilege Escalation</h2>
<p>Every privileged operation, installs, removals, holds, repository additions, DKMS builds, and grub updates, goes through one fixed entry point: <code>pkexec /usr/lib/xkm/xkm-helper &lt;subcommand&gt; [args...]</code>. This is a deliberate change from earlier versions, which called <code>pkexec apt install</code>, <code>pkexec apt-mark hold</code>, and similar commands directly for each operation.</p>
<p>The helper is installed to a fixed system path and registered with a single PolicyKit action, <code>com.xanmod.kernel.manager.helper</code>. It only recognizes a fixed set of subcommands (<code>install</code>, <code>remove</code>, <code>hold</code>, <code>unhold</code>, <code>update-sources</code>, <code>add-repo-xanmod</code>, <code>add-repo-liquorix</code>, <code>update-grub</code>, <code>dkms-autoinstall</code>, <code>reboot</code>) and refuses anything else outright. Every package name and kernel version argument is re-validated inside the helper against strict regexes, on top of the validation already performed client-side, so the helper itself is the actual trust boundary, not the GUI process. This centralizes every privileged code path behind one small, reviewable script instead of scattering raw <code>pkexec apt ...</code> calls throughout the application.</p>
<p>XKM tracks consecutive <code>pkexec</code> failures with a counter. If pkexec fails twice in a row, a yellow warning bar appears at the top of the window explaining that privilege escalation seems to be failing. This helps users in restricted environments (for example, systems without sudo rights, or locked-down enterprise configurations) understand why operations aren't working. The banner dismisses itself automatically if a subsequent pkexec call succeeds.</p>
<hr>
<h2>Search &amp; Filtering</h2>
<p>The search bar applies to all three tabs simultaneously. For XanMod, filtering checks both the text query and the selected flavor at once, using a custom filter model, for the reasons described in "XanMod Flavors" above. Liquorix uses a simpler text-only filter against the package's display string (name, version, and status tags).</p>
<p>Both filters are debounced: a 250ms single-shot timer is (re)started on every keystroke, and the actual filtering only runs once the user stops typing for 250ms. This prevents every intermediate keystroke from triggering a potentially expensive rebuild.</p>
<p>For the Mainline tab, filtering is done manually inside the card rebuild routine. Each version group and each meta-package is checked against the query string before a card is constructed for it. Groups with no matching packages are skipped entirely, so a search for <code>6.14</code> would only show cards for the 6.14.x version groups and hide everything else.</p>
<hr>
<h2>Logging</h2>
<p>Every privileged operation starts a log session. A log file is created in <code>~/.config/xanmod-kernel-manager/logs/</code> with a filename combining the operation type and a timestamp (e.g. <code>install_2026-07-09_14-32-01.log</code>).</p>
<p>All subprocess output is written to both the on-screen log view and the file simultaneously. The file handle is kept open for the duration of the operation and closed when the session ends, ensuring output is never lost even if the application crashes mid-operation.</p>
<p>The on-screen log auto-scrolls to the bottom as new lines arrive.</p>
<p>The log view is hidden by default behind a checkable <strong>Show Details</strong> button (<code>btn_details</code>), which expands a collapsible log panel. XKM automatically checks this button and shows the log panel when starting any operation, so the user doesn't have to manually reveal it to see what's happening.</p>
<hr>
<h2>Configuration</h2>
<p>XKM stores its configuration as a JSON file at <code>~/.config/xanmod-kernel-manager/config.json</code>. The config is loaded and saved using module-level functions (<code>load_config</code>, <code>save_config</code>) rather than instance methods, so any part of the codebase can access it without holding a reference to a specific object.</p>
<p>The config tracks:</p>
<ul>
<li><code>auto_check_hours</code>: how often to automatically refresh the package list (default: every 6 hours)</li>
<li><code>auto_remove_after_install</code>: whether to automatically run auto-remove after a successful install (default: off)</li>
<li><code>win_size</code>: the last window size, restored on next launch</li>
<li><code>dark_mode</code>: whether the Griffin dark theme is active</li>
</ul>
<p>The window size is saved when the window closes. The auto-remove checkbox state is also saved at close time. All other settings take effect immediately when changed.</p>
<p>If the config file doesn't exist or can't be parsed, all values fall back to the defaults defined in <code>DEFAULT_CONFIG</code>. Partial configs are supported; any missing keys are filled in from defaults at load time.</p>
<hr>
<h2>Update Checker</h2>
<p>A few seconds after the window opens, XKM fetches the latest release information from the GitHub API in a background thread. It compares the remote version tag against the current <code>APP_VERSION</code> string using a tuple comparison on the numeric version components.</p>
<p>If a newer version is available, a persistent notification banner appears with a button to open the release page. The banner has no timeout; it stays visible until dismissed. If no update is found, or if the network request fails for any reason, nothing happens and no error is shown.</p>
<p>Version strings are split on both dots and hyphens, and only numeric segments are compared. This means tags like <code>v2.1.0</code> and <code>2.1.0</code> are handled identically, and pre-release suffixes that aren't purely numeric are ignored rather than causing a crash.</p>
<hr>
<h2>Version Comparison</h2>
<p>XKM uses <code>apt_pkg.version_compare</code> for all kernel version sorting. This is the same comparison function apt itself uses, which correctly handles the complex versioning schemes Ubuntu kernels use (e.g. <code>6.14.0-37</code> vs <code>6.14.0-38</code>, or epoch-prefixed versions).</p>
<p>The comparison is wrapped in a small helper that falls back to a basic Python string comparison if <code>apt_pkg.version_compare</code> raises an exception, which can happen with malformed version strings.</p>
<p>Version sorting is used in three places: ordering packages within a family (active first, then installed, then available, then newest-first within each group), ordering version cards in the Mainline tab, and in the auto-remove logic to determine which versions are "old enough" to be candidates for removal.</p>
<hr>
<h2>Security Considerations</h2>
<p><strong>Package name and kernel version validation, checked twice</strong>: before any package name or kernel version is passed to a privileged operation, it's checked against a regex that only allows characters valid in Debian package names (or, for kernel versions, the version-token pattern used under <code>/usr/lib/modules</code>). This happens once in the GUI process before the <code>pkexec</code> call is built, and again, independently, inside <code>xkm-helper</code> once the call reaches the privileged process. The helper-side check is the one that actually matters for security; the GUI-side check exists mainly to fail fast and give a clear error before ever invoking <code>pkexec</code>.</p>
<p><strong>Single privileged entry point</strong>: rather than composing separate <code>pkexec apt ...</code>, <code>pkexec apt-mark ...</code>, and <code>pkexec dkms ...</code> calls throughout the codebase, every privileged action goes through one fixed, minimal helper script with a hardcoded subcommand vocabulary. This keeps the entire privileged surface reviewable in one place instead of scattered across the application.</p>
<p><strong>No <code>shell=True</code></strong>: all subprocess calls use list arguments rather than shell strings. Arguments built by XKM never pass through shell interpolation on their way to <code>xkm-helper</code>.</p>
<p><strong>No direct apt library writes</strong>: all write operations (install, remove, hold) use subprocesses through the helper rather than the <code>python-apt</code> library's write interfaces. This is intentional: <code>python-apt</code>'s write path is less tested for edge cases and doesn't easily integrate with <code>pkexec</code>-style privilege escalation.</p>
<p><strong>Stderr suppression scope</strong>: the stderr redirect used during cache initialization is scoped tightly using <code>try/finally</code> to guarantee the real stderr is always restored, even if an import or initialization raises an exception.</p>
<hr>
<h2>Self-Tests</h2>
<p>XKM includes a suite of unit tests that can be run without a display, a running desktop, or any apt packages installed. They cover the classification functions (<code>is_xanmod_name</code>, <code>is_liquorix_name</code>, <code>is_generic_kernel_name</code>), the flavor extractor, the kernel version regex, and the update checker's version comparison logic.</p>
<p>Run them with:</p>
<pre><code class="language-bash">python3 XKM --test
</code></pre>
<p>The tests use Python's built-in <code>unittest</code> module and exit with code 0 on success or 1 on failure, making them suitable for use in CI pipelines. They are pure logic tests, no PyQt6, no apt cache, no filesystem access, so they run in any environment that has Python 3 available.</p></body></html>