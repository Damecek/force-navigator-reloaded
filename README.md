# Force Navigator Reloaded for Salesforce

<p align="center">
  <img src="web/icon-light.svg" alt="Logo"/>
</p>

## Overview

Force Navigator Reloaded for Salesforce is a Chrome extension that provides keyboard-first navigation in Salesforce
Lightning. Its command palette lets admins and developers search Setup, objects, flows, Apex code, permissions, users,
and other org destinations without leaving the keyboard. It is available directly from the
[Chrome Web Store](https://chromewebstore.google.com/detail/iniflnopffblekndhplennjijdcfkeak?utm_source=github).

## Features

- **Command Palette**: Access a powerful command interface with keyboard shortcut (`Ctrl+Shift+L` on Windows or
  `Cmd+Shift+P` on Mac),
  this can be configured in the chrome shortcut settings (`chrome://extensions/shortcuts`)
- **Open in a New Tab**: Hold `Shift`, `Ctrl`, or `Cmd` while selecting a command to keep the current page open
- **Fast Navigation**: Quickly search and navigate to Salesforce records, flows, list views, and setup pages
- **Aura Navigation**: Uses Salesforce Aura navigation events when available, with URL fallback for reliability
- **SLDS Integration**: Uses Salesforce Lightning Design System for a native look and feel
- **Modern Architecture**: Built with [LWC OSS](https://lwc.dev/) (Lightning Web Components) for composable UI
- **Dynamic & Configurable Commands**: Fetches and caches Salesforce setup menu items, SObjects, custom settings, Flows, Apex classes,
  Apex triggers, Experience Cloud Workspaces and Builders, Lightning apps, Permission Sets, Permission Set Groups,
  active Users, and Login As actions directly from your org. Edit the JSON settings to include or exclude specific
  command sources from the palette.
- **Web Console**: Launch the Web Console IDE directly for the current org, alongside the existing Developer Console command. Web Console must be available to your Salesforce user.
- **Search Prefix**: Type `?` followed by a term to open Salesforce global search results directly from the palette
- **Command-Controlled Palette Closing**: Commands can keep the palette open after execution when appropriate
- **Loading Feedback**: A spinner is displayed while refresh-oriented commands are rebuilding the command list
- **Virtual Scrolling**: Only visible commands are rendered, keeping performance high even with thousands of commands
- **Usage-based Sorting**: Frequently executed commands appear higher in search results
- **Usage Counts**: Positive usage counts appear next to commands in the palette, stay synchronized after execution,
  and can be hidden in Settings
- **Usage Insights**: Review command execution counts directly on the Settings page to understand which commands power
  workflows the most
- **Review Request Command**: After real extension activity, the palette can show
  `Extension > Review Force Navigator Reloaded`, which opens the Chrome Web Store reviews page once and then disables
  itself
- **Optional My Domain Auto-login**: Toggle auto-login from the Settings page. When enabled, the extension can auto-login on supported `*.my.salesforce.com` login pages, including username-first prompts, for already authorized orgs. Auto-login needs the OAuth scope `web`; if the token is missing it, auto-login stops and the palette offers `Extension > Authorize` for explicit re-authorization
- **Key-bound Tokens (DPoP)**: New authorizations bind the access and refresh tokens to a signing key that stays in
  the browser profile. Salesforce rejects a bound token that is presented without a proof from that key
- **Welcome Page**: Automatically opens after first install with a quick start guide, authorization help with copyable
  administrator instructions, shortcut tips, and review link
- **Authorization Feedback**: Failed authorizations are explained in the OAuth window and as a native Salesforce toast
  in the originating tab, including the case where an administrator has to install the connected app first

### Fuzzy Search

The command palette uses the [uFuzzy](https://github.com/leeoniya/uFuzzy) library for efficient searching. Latin
diacritics are ignored during matching, so `farkas` can find `farkaš`, and CamelCase metadata names are split into
searchable words, so `apex jso modul` can find `Apex Class > JsonRpcModuleBuilder`. Every matched term is highlighted to
make the best result easier to scan.

## Installation

### Salesforce CLI plugin

The companion Salesforce CLI plugin opens an interactive command palette with `sf navigator open -o my-org`.
Type to filter, move with the arrow keys, and press Enter to open the selected page using your existing CLI authorization.
An optional query prefills the palette. Frequently used commands rise to the top, and `? text` opens Salesforce global
record search. Results align command labels, sources, and usage counts in separate columns. All supported navigation
sources, Object Manager sections, and flow variants are enabled by default.
Use `--source` to select categories or `--exclude-source` to leave categories out. Custom settings are a separate
`custom-settings` category, so `--source objects` does not include them. A loading indicator shows when the
plugin fetches commands from your org on a cache miss or refresh. Add `--debug` to inspect cache status and Salesforce
request timings; combine it with `--refresh` to measure loading from the org. Navigation commands open pages; they do not save
records or deploy metadata.

With [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) installed, the published plugin is installed with:

```sh
sf plugins install force-navigator-reloaded
sf navigator open -o my-org
```

Salesforce CLI downloads the built package; no checkout or local build is required. It may ask you to trust this unsigned
community plugin. Update installed plugins with `sf plugins update`.

See [CLI installation and usage](docs/cli-plugin.md), [contributor setup](docs/cli-plugin.md#contribute),
and [maintainer release instructions](docs/cli-release.md).

### From Chrome Web Store

You can install the latest published version directly from
the [Chrome Web Store](https://chromewebstore.google.com/detail/iniflnopffblekndhplennjijdcfkeak?utm_source=github).
Please note that updates are published manually, and due to the review process—which can take several days—the store
version might occasionally lag behind the latest release.

### Manual Installation (Developer Mode)

1. Download `force-navigator-reloaded-<version>.zip` from the [GitHub Releases page](https://github.com/Damecek/force-navigator-reloaded/releases)
2. Extract the archive
3. Open Chrome and navigate to `chrome://extensions`
4. Enable **Developer mode** in the top-right corner
5. Click **Load unpacked** and select the extracted folder

## Usage

1. Navigate to any Salesforce Lightning page
2. Press `Ctrl+Shift+L` (or `Cmd+Shift+P` on Mac) to toggle the command palette. If the palette is open but not focused, the shortcut refocuses its input.
3. Type commands or search terms to find what you need
4. Type `?` followed by a search term such as `?boyz 123` to open Salesforce global search results
5. Press Enter to execute the selected command
6. Press `Esc` or the same shortcut again to close the command palette when it has focus
7. Use the `?` help button in the palette header (or the toolbar icon) to open the extension popup with shortcuts,
   Settings, and authorization help
8. Use the Settings page to edit the JSON configuration, tailoring which command sources (Setup nodes, objects, flows,
   Apex classes, Apex triggers, Experience Cloud sites, lightning apps, permission sets, permission set groups, users,
   login as) appear in the palette
9. After enough command activity, use `Extension > Review Force Navigator Reloaded` to open the Chrome Web Store reviews
   page. The command disables itself after opening the page.

### Supported Domains

- _\*.force.com\*_
- _\*.my.site.com\*_
- _\*.salesforce-setup.com\*_
- _\*.builder.salesforce-experience.com\*_

## Authorization & Connected Apps

Force Navigator Reloaded authorizes to Salesforce with the **OAuth 2.0 PKCE** flow declared in `src/manifest.json`. The
extension reads Setup menus, objects, flows, and other metadata through a Salesforce connected app; until an org is
authorized, the palette offers only `Extension > Authorize` and `Extension > Options`.

### How to authorize an org

1. Open any Lightning page of the org and open the command palette.
2. Run `Extension > Authorize`. Salesforce opens a window; sign in if asked and choose **Allow**.
3. When the window closes, the palette reloads the org's commands and shows a confirmation toast. Tokens stay in local
   extension storage and are refreshed automatically.

The extension requests the `api` and `refresh_token` scopes, plus `web` while a feature that starts a Salesforce
browser session is enabled: Login As commands (on by default) or My Domain auto-login. To authorize without `web`,
turn both off in Settings before you run `Extension > Authorize`. When one of them is on and the stored grant lacks
`web`, the palette also offers `Extension > Authorize`; navigation and Login As commands stay in the palette.
Authorization is per org and per browser profile.

### Proof of possession (DPoP)

Every new authorization uses [OAuth 2.0 DPoP (RFC 9449)](https://www.rfc-editor.org/rfc/rfc9449.html). The extension
generates an ES256 key pair for the grant, sends its thumbprint with the authorization request, and proves possession
of the key on the token exchange. Salesforce then issues tokens of type `DPoP`.

- Each token refresh and each REST or Tooling API request carries a fresh signed proof for that method, URL, and access
  token. Salesforce returns 401 for a bound access token without a valid proof, and refuses a bound refresh token
  without one.
- The private key is a non-extractable `CryptoKey` in the extension's IndexedDB. Extension code can sign with it and
  cannot read or export it. The key is never written to `chrome.storage`, never synced, and never leaves the browser
  profile. Each org has its own key, and a new authorization replaces it.
- My Domain auto-login and private Login As start the browser session through the Salesforce UI Bridge API
  (`/services/oauth2/singleaccess`). The opened URL carries a short-lived one-time code. The access token is not put
  into a URL. Salesforce allows this only for a grant with the `web` scope. With a grant from an earlier
  authorization that lacks it, Login As opens the private window at the Salesforce sign-in page until you authorize
  again.
- Authorizations made before this version stay bearer grants and keep working while Salesforce accepts them.
  Salesforce does not bind an existing bearer refresh token, so an org moves to a bound grant the next time you run
  `Extension > Authorize`.
- The palette offers `Extension > Authorize` when a bound grant cannot be used: the browser profile lost the key (for
  example after its site data was cleared), the grant was revoked, or Salesforce starts requiring DPoP for a grant
  that is still a bearer grant. Authorizing again creates a new key and a new bound grant.

DPoP protects tokens that leak from storage, logs, or the network. It does not protect against software that controls
the browser profile itself, because that software can ask the extension's key to sign. Protocol evidence, the key
lifecycle, and the rollout plan are in [docs/oauth-dpop.md](docs/oauth-dpop.md).

### Token refresh, rotation, and idle expiry

The background service worker refreshes the access token about 20 hours after it was issued, or when Salesforce rejects
a request with 401. Only one refresh runs per org at a time. Tabs and requests that arrive while it runs wait for it,
and a request rejected with an already replaced access token reuses the stored token instead of refreshing again. This
keeps the extension compatible with refresh token rotation, where Salesforce revokes the whole token family when an
old refresh token is reused.

- A refresh result never overwrites or clears a newer authorization that was stored while the refresh was running.
- `invalid_grant` (revoked, rotated out, or idle-expired refresh token) clears the org's stored token, and the palette
  offers `Extension > Authorize` again.
- Before a refresh request leaves the extension, its token is marked as pending in persistent storage. If the response
  is lost or the worker stops before new credentials are saved, the submitted token is never reused. Run
  `Extension > Authorize` to recover. This conservative recovery also applies after a server error.
- When the server returns no new refresh token, the extension keeps the previous one. Apps without rotation keep
  working unchanged.

Salesforce enforces the idle refresh-token lifetime. The extension does not keep tokens alive in the background, so an
org left unused for longer than the connected app's idle limit needs `Extension > Authorize` again. Rollout status of
the connected-app settings is tracked in [docs/oauth-refresh-hardening.md](docs/oauth-refresh-hardening.md).

### When an administrator has to install the connected app

Org policy can require that a Salesforce administrator installs the connected app before any user can authorize it.
Salesforce then shows an OAuth error instead of the consent page:

```text
error=invalid_client
error_description=app must be installed into org
```

The extension recognizes this error, explains it in the OAuth window and in the Salesforce tab, and links to the help
on the welcome page (`Authorization help` in the extension popup). Approving access in the consent window is therefore
not always sufficient, and installing the Chrome extension is not the same as installing the connected app in the org.

Administrator steps:

1. In Setup, enter **Connected Apps OAuth Usage** in Quick Find.
2. Find the app for the build in use: **Force Navigator Reloaded Prod** for the Chrome Web Store extension,
   **Force Navigator Reloaded Dev** for a local development build.
3. **Allowed** does not mean **Installed**. Click **Install** next to the app and confirm.
4. If the org limits the app to admin-approved users, open the installed app, set Permitted Users accordingly, and
   assign the user's profile or a permission set.
5. Ask the user to run `Extension > Authorize` again and choose **Allow**.

The welcome page contains a copyable message with these steps for administrators.

### Other authorization messages

- **Authorization was not completed**: the OAuth window was closed before Salesforce confirmed access. Run
  `Extension > Authorize` again.
- **Authorization was declined**: **Deny** was chosen on the consent page. Run the command again and choose **Allow**.
- **Salesforce reported an authorization error**: retry, and if it persists share the reported error code with your
  administrator. The extension never shows tokens, authorization codes, or full OAuth URLs.

### Where do the connected apps live?

- Two connected-app definitions live in `sf/force-app/main/default/connectedApps`:
  - `Force_Navigator_Reloaded_Prod.connectedApp-meta.xml`
  - `Force_Navigator_Reloaded_Dev.connectedApp-meta.xml`
- Both apps were **created and configured once** in the author's developer org. They are bound to the stable extension
  IDs:
  - Production ID `iniflnopffblekndhplennjijdcfkeak`
  - Development ID `fjcokiadigpmkojdlhbkbhimkcmjokon`

### Do I have to deploy the connected app metadata to my org?

**No.** Nobody deploys this metadata to a customer org. Salesforce keeps the connected-app definition in its
infrastructure, and installing the app through **Connected Apps OAuth Usage** only registers it in your org. That
installation is an org policy step performed by an administrator; it is different from deploying metadata, and
different from installing the Chrome extension.

Even if the original developer org is deleted, Salesforce retains the connected-app metadata. At that point the app
becomes read-only. Any future changes (redirect URIs, scopes, secret rotation) would require the author to redeploy a
fresh connected app and update the extension's consumer key. End users would not need to take action.

## Development

### Local Setup

1. Clone this repository
2. Run `npm install` to install dependencies
3. Run `npm run dev-build` for a one-time development build (preferred for automation/agent usage), or `npm run dev` to
   build the extension in watch mode
4. Open Chrome and navigate to `chrome://extensions/`
5. Enable **Developer mode** and load the `dist` directory as an unpacked extension

### Project Structure

- **Background Script** (`src/background`): Service worker that manages extension lifecycle, listens for keyboard
  commands, and handles cross-context communication
- **Content Script** (`src/content_scripts`): Injects the LWC app into Salesforce pages and handles communication with
  the background script
- **LWC Components** (`src/lwc/modules`): Lightning Web Components grouped by context:
  - `shared` for reusable components
  - `content` for content-script command palette modules
  - `options` for options-page modules
  - `welcome` for welcome-page modules
- **Popup** (`src/popup`): Provides quick usage tips and links to settings and GitHub, with automatic light/dark theme
  styling
- **Options Page** (`src/options`): Settings UI built with LWC modules from `src/lwc/modules/options`
- **Welcome Page** (`src/welcome`): Post-install onboarding page built with LWC modules from `src/lwc/modules/welcome`
- **Shared Utilities** (`src/shared`): Common modules for background and content scripts, including the Channel messaging wrapper and settings management
- **Navigation Core** (`src/navigator`): Browser-independent Salesforce queries, command descriptors, and fuzzy matching shared by the extension and CLI
- **Salesforce CLI Plugin** (`packages/sf-plugin`): Interactive command palette and authenticated navigation using existing `sf` org aliases

### Build & Toolchain

- **Webpack + Babel**: Builds and bundles the extension into `dist/`
- **LWC**: Uses Lightning Web Components via lwc-webpack-plugin
- **Code Quality**: Prettier and ESLint configured with Salesforce LWC standards
- **Git Hooks**: Husky pre-commit hook runs formatting
- **CI releases**: GitHub releases contain the extension ZIP and a built CLI plugin tarball from the same tag. Extension releases also publish to the Chrome Web Store; CLI releases publish to npm through a separate workflow. See the [maintainer release runbook](docs/cli-release.md) for both release paths and artifact recovery.
- **Manifest Key Injection**: `webpack` injects the extension `key` and OAuth consumer key based on build mode. This keeps the extension ID stable for authentication.

### Salesforce API Compatibility

Salesforce requests use the version pinned by `SALESFORCE_API_VERSION` in `src/shared/constants.js`, currently API 62.0.
The pin is advanced deliberately and only after every command source has been compared on an upgraded sandbox and an org
on the preceding Salesforce release. During a staggered release window, the preceding generally available API version is
the highest safe bump candidate. The version is intentionally fixed per extension build instead of being calculated from
each org's latest version, so every installation uses the same API contract.

API versioning does not prevent Salesforce from adding metadata records to older API responses after an org upgrade.
Consumers must therefore continue to tolerate unknown or incomplete metadata records.

### Available Scripts

- `npm run build`: Build the extension for production
- `npm run dev-build`: Build the extension for development
- `npm run dev`: Build with watch mode for development
- `npm test`: Run the automated tests, including dependency singleton checks
- `npm run lint`: Run ESLint on source files
- `npm run lint-fix`: Fix ESLint issues automatically
- `npm run format`: Format code with Prettier
- `npm run release`: Increment the minor version, sync `src/manifest.json`, create an annotated release tag, and push the release commit and tag

Connected apps are configured for a specific extension ID. Same app is reused across any Salesforce org without actual
deployment, even if the org where the app lived is deleted.

## Roadmap

See [GitHub Issues](https://github.com/Damecek/force-navigator-reloaded/issues) for planned features and development
tasks.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

If you enjoy using Force Navigator Reloaded, please consider leaving a
[review on the Chrome Web Store](https://chromewebstore.google.com/detail/force-navigator-reloaded/iniflnopffblekndhplennjijdcfkeak/reviews?utm_source=github).
Your feedback helps the project grow.

## License

[MIT License](http://en.wikipedia.org/wiki/MIT_License)

## Privacy Policy

This extension only runs locally in communication with your instance of Salesforce. No data is collected from any user, nor is extension activity tracked or reported to a third-party.

## Terms of Service

This extension is not intended to support the work of any individual or organization that is discriminatory or outright illegal.
