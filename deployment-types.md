# Deployment types

A starter list of the ways the timer can be deployed, taken from what the repo and its issues already record. Edit freely: add, remove, reorder, rename.

Status words: **works** (checked by the owner), **partly**, **untested**, **not started**, **rejected**.

## Desktop: run from a clone of this repo

### 1. `./countdown` (file mode, the default)
- **What:** the launcher (a Node script) opens `app/countdown.html` from disk in a chrome-less Chromium app window (`--app=`), using the timer's own Chromium profile.
- **Status:** **works** on Kubuntu (Plasma 6, Wayland, snap Chromium). It's the owner's Quick Launch entry (Exchange 164).
- **Good:** no server needed; no 500 px minimum width; chimes without a click; KDE draws the title bar.
- **Limits:** needs a clone, and Node and a Chromium-family browser on `PATH`. No service worker or install button on `file://`.

### 2. `./countdown --server`
- **What:** the same window, served by `server.js` on `localhost`, which stops by itself ~3 min after the last window closes.
- **Status:** **works** (Kubuntu).
- **Good:** gets the service worker and the install button. **Limits:** needs Node.

### 3. Menu entry from `./countdown --install-desktop`
- **What:** writes `~/.local/share/applications/countdown-timer.desktop`, which runs the launcher, with 5- and 25-minute right-click actions.
- **Status:** **partly.** Running the file works, but the entry didn't show in the owner's KDE menu and couldn't be added to Quick Launch (Exchanges 140–146). Set aside, not to be reopened unprompted.
- Related: #16.

### 4. Other Linux desktops (Fedora KDE Plasma, …)
- **What:** options 1–3 on Fedora.
- **Status:** **untested.** Flatpak Chromium isn't detected by the launcher.
- Related: #19 (decision: Fedora's Chromium package or Flatpak?).

### 5. Mac / Windows, run from a clone
- **Status:** **not started.** The launcher needs Node, looks for a browser only on `PATH`, and has never been tried there. It's probably only worth doing if someone will run from a clone there.
- Related: #19.

## Desktop: installed as an app (PWA)

### 6. Installed in Google Chrome / Chromium from `localhost`
- **What:** ⋮ → Install (or the page's install button) from a `./countdown --server` address.
- **Status:** **partly.** The owner's copy is installed in Google Chrome from `http://localhost:8765/` (Exchanges 111–112), and it chimes (Exchanges 131–132).
- **Limits:**
  - Chrome gives every installed web app a minimum content width of **500 px** and a title bar with ⋮, the puzzle piece, minimise and maximise. A page can't change any of that (#31).
  - It needs `server.js` on port 8765, or the service worker's cache.

### 7. Installed from a hosted address (VPS)
- **What:** `app/` served over HTTPS from the owner's VPS, installed from there on any desktop (Linux, Mac, Windows).
- **Status:** **not started.** Waiting on decisions: domain, web server, deploy method.
- **Limits:** the same Chrome window limits as option 6.
- Related: #17 (prerequisite); #20 use cases 1 and 3.

## Phones and tablets

### 8. Android (the owner's Samsung Note 20; any Android device)
- **What:** installed from the hosted address via Chrome's "Install app" / "Add to Home screen".
- **Status:** **not started.** It needs hosting (#17) and touch controls (#18: the controls currently need hover).
- Related: #20 use cases 2 and 4.

### 9. iPhone / iPad
- **What:** Safari → Share → Add to Home Screen, from the hosted address.
- **Status:** **not started.** Needs #17 and #18. Safari's rules for the chime and keeping the screen awake are not checked.
- Related: #20 use case 5.

## Other wrappers

### 10. Electron
- **What:** a small `main.js` opening `app/` in an Electron window: any size, no title bar if wanted, chime allowed.
- **Status:** **not started**; considered in Exchange 165. The owner is fine with option 1 for now.
- **Costs:** it bundles its own Chromium (~100 MB), which breaks "no runtime dependencies", and it needs Electron upgrades for security fixes.

## Open questions
- Which of these do you actually want? (Mark the rest **rejected**, so they stop coming up.)
- Is one hosted address (#17) going to serve all the install-as-app options (6–9)?
