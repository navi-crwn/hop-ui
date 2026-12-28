# Changelog

All notable changes to `hop/ui` are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions are git tags. The apps pin a commit of `main`, so most changes below reach them before they are tagged.

## [Unreleased]

## [0.5.2] - 2026-12-28

Backwards compatible. Update for people who use the keyboard or read small text with difficulty.

### Changed

- Keyboard focus in the switchers, the danger dialog, the Save button and the error page uses the colour in `--hop-focus` when the app sets one. Without it, the line is darker in light mode and lighter in dark mode: at least 5 : 1 against the page.
- Stronger grey for the small text in the footer, the language menu and the note beside the Save button, and a stronger colour for the code on the error page and for "Sign out" under the pointer. All of them are above 4.5 : 1 now.
- The column titles in the footer are `h2`, so the headings of a page no longer skip a level. The look is the same.
- The name of the language button holds the letters it shows ("Language: EN"), so voice control finds it.
- README (and its 8 translations): install version 0.5.1. The text still told you to use `dev-main`.

## [0.5.1] - 2026-12-27

Backwards compatible: nothing changes unless an app sets the new option.

### Added

- `hop-ui.assets.local_base`: when set (for example `/hop-assets/`), every asset URL under `https://hel.ink/hop-assets/` in the manifest points to that base instead, so a self-hosted hub serves the fonts, floating tiles and app marks from its own `/hop-assets/` and its pages make no request to hel.ink. The integrity hashes stay the same. `Assets::localize()` and `Assets::origin()` are public for apps that build their own tags.

### Changed

- `<x-hop::fonts />` sends its preconnect hint to the host the font stylesheet really comes from, and none when it is served from the same host.

## [0.5.0] - 2026-12-27

Every change keeps working in an app that does not use the new parts: no prop was removed and nothing has to change in an app before it upgrades.

### Added

- `<x-hop::error-page />` and the views `hop::errors.403`, `hop::errors.404` and `hop::errors.500`: one error page for every Laravel app, with the app's name and mark, a short menu (the app's own links, then the installed HOP apps), one plain sentence, and "Back" and "Home". The app chooses the words ("Page not found", "Link not found", …); each code has plain defaults. The page has its own small stylesheet and needs no Vite build, so it also draws when the app is broken. An app uses it with `@include('hop::errors.404')` in `resources/views/errors/404.blade.php`.
- `Hop\Ui\Format` with `<x-hop::number />`, `<x-hop::money />`, `<x-hop::time />` and the Blade directives `@hopNumber`, `@hopMoney`, `@hopDate` and `@hopAgo`: numbers, money and dates in the reader's language ("1,532" in English, "1.532" in Indonesian, "Rp 65.000", "3 hari yang lalu"). It uses intl when the server has it and a table of the nine languages when it does not.
- `<x-hop::danger-dialog />`: the dialog for an action that cannot be undone. The title names the object, one sentence says what happens, the button is named after the action, and preset reasons are optional. A native `<dialog>` with a real form; Cancel has the focus.
- `<x-hop::save-button />`: Save in the primary colour once a form has unsaved changes, muted with the reason next to it while there is nothing to save or while the app says why it cannot save.
- `<x-hop::sidebar-more />`: a light sidebar foot, with Help, Feedback, Announcements, Terms, Privacy, Changelog and GitHub under one "More" fold, then "Part of HEL.ink".
- `<x-hop::account-menu />` takes `admin-url`, `help-url`, a slot for more entries, and `palettes`, which puts the colour choice (Classic, Mist, Sand) in the account menu instead of the sidebar.
- `Apps::installed()`, `Apps::family()`, `Apps::isProduction()`, `Apps::hubUrl()` and `Apps::siteUrl()`, and the optional config `hop-ui.installed` (a list of slugs) for a host that knows which apps it runs.
- The package's own translations (`lang/*.json`, nine languages) for every text its components show. An app's own catalog wins for the same key.

### Changed

- The "HOP family" sidebar block, the app switcher, the family section and the footer list only the apps installed here, each at this install's address. A self-hosted install never links to a production `*.hel.ink` app (the address `config/hop.php` ships with when the `.env` has none), and an app that is switched off or has no address is left out. With nothing to list, the sidebar block is not drawn at all. On the public hel.ink family nothing changes.
- One brand: the hub entry is "HOP ID" (was "HOP"), the footer and the sidebar foot say "Part of HEL.ink" (was "Part of Hop Easy Link") and link to hel.ink on the public family or to the install's own hub, and the account menu entry is "Your HOP ID" (was "Account (HOP ID)").
- The footer's "Report abuse" link goes to LinkHop's report form only when LinkHop is installed; otherwise it is left out (it used to point to link.hel.ink everywhere). `abuse-url` still sets it.
- `Assets::manifest()` falls back to the bundled copy when the cache store itself fails, so an error page still draws during a database outage.

## [0.4.1] - 2026-11-16

### Added

- Footer: an app can show a "Feedback" link under Support, right after Help, by giving the footer the address of the hub's feedback form. The link opens the form where people send an idea or report a problem. Without that address the footer looks exactly as before, so apps that do not use it need no change.
- Family menu: the app switcher takes an optional open callback that rewrites where each app leads, so an app can send a signed-in member to the app's dashboard instead of its public page. Without it nothing changes.

## [0.4.0] - 2026-11-11

### Added

- PayHop (pay.hel.ink) in the bundled fallback manifest and the family menus, switcher and footer, and a `pay` menu icon (`Apps::ICONS`) for it.
- `scripts/check-hop-family.sh` accepts `--ref <branch|sha>` (or `HOP_FAMILY_REF`) to compare against another HEL.ink ref, and `--from <file>` (or `HOP_FAMILY_FILE`) to compare against a local copy of `docs/hop-family.md`. Without them it behaves as before (HEL.ink `main`). The script is byte-identical in every HOP repository.
- A test that the family list equals the public apps of the bundled manifest, so adding an app to the manifest needs no test edit.

### Changed

- The bundled fallback manifest is the hub's hop-assets v9 manifest (copied unchanged from HEL.ink `public/hop-assets/apps.json`); the asset URL tests expect v9. The docs page loads its fonts from v9 and lists PayHop.
- The family table in all nine READMEs lists PayHop.
- `<x-hop::footer />` accepts an optional `brand` slot, rendered in place of the family row when given, and a deprecated, ignored `languages` prop. `Assets` imports `Vite` instead of using its full class name. These match the hub's copy of this package; nothing else changes without a `brand` slot.
- `NavTest` and `ChromeTest` set their own `hop.*` config instead of relying on the hub app's, and the hub-layout test is dropped (it needed the hub's `User` model and routes). The package tests run inside a host app: the hub's `php8.3 vendor/bin/pest packages/ui/tests`.

## [0.3.0] - 2026-11-10

### Added

- The footer component shows the family row as the first row inside the footer, for everyone and in both looks: the HOP ID mark and "Part of Hop Easy Link" (linking to hel.ink). "Part of" is translated in all nine languages; the name stays in English.
- `<x-hop::ui />`: hel.ink's `hop-ui.js` and `hop-ui.css` (hop-assets v5), the shared dialogs `HopUI.alert`, `HopUI.confirm` and `HopUI.prompt` that replace the browser's own, and the "Hide · Shows again next week" button on `[data-hop-remind]` reminder cards. The bundled fallback manifest is the hub's v5 manifest (v4 plus the two files).
- FileHop (file.hel.ink) in the bundled fallback manifest, so the family menus, switcher and footer list it even when hel.ink cannot be reached.
- The bundled manifest is the hub's hop-assets v3 manifest, unchanged (fonts, tiles with FileHop's, marks and SRI hashes); the docs page loads the fonts from v3.
- A `file` icon for FileHop's menu entry, the same as the hub's copy of this package.
- `<x-hop::family-nav />`, the "HOP family" block for a dashboard sidebar (HOP ID first, then the other public apps with their marks, the current app left out), and `<x-hop::account-menu />`, the top bar menu with name, email, HOP ID, settings and sign out. The family dashboard layout keeps the primary action, language, theme and account menu in the top bar and the app list in the sidebar.
- `Hop\Ui\Locales`, the one list of nine languages: `en`, `zh-CN`, `de`, `id`, `ja`, `pt-BR`, `es`, `fr` and `ru`. `normalize()` maps the older `zh` and `pt` to `zh-CN` and `pt-BR`, and anything else, such as the retired `ar`, to English.
- `<x-hop::language-switcher />`, showing each language by its native name and a short code, and `<x-hop::app-switcher />`, an accessible dropdown of the family apps. Both close on Escape and move with the arrow keys.
- `<x-hop::footer />`, a columnar footer with the app's links, support, policies, the HOP family list, a language row and a link to the app's changelog.
- Screenshots of the components in the README.

### Changed

- The bundled fallback manifest is the hub's hop-assets v6 manifest: LinkHop and BioHop have new pixel marks (8x8 and 9x9) and FileHop keeps its pixel mark with PNG icons. Nothing else changed from v5.
- Arabic is removed from the language set, and right-to-left languages are not supported.
- The family typography is Inter and Instrument Serif (with JetBrains Mono).
- The HOP ID mark is the official jumping rabbit, and the bundled manifest lists PixelHop at `pixel.hel.ink`.
- The README is rewritten to match the code. It no longer documents a `color` prop on `pill`, a `localStorage` theme sync the package never had, or a `^0.1.0` constraint. The product page is corrected the same way.
- Added this changelog.

### Removed

- The footer's language row and its `languages` prop: the language menu in the top bar is the one place to switch language. The copyright line stays, right-aligned on desktop and centred on phones.

## [0.2.1] - 2026-11-02

### Fixed

- Refreshed the bundled asset manifest after `hop-float.css` changed on hel.ink.

## [0.2.0] - 2026-11-02

### Added

- `<x-hop::fonts />`, `<x-hop::float />`, `<x-hop::family />` and `<x-hop::back />`, and `Hop\Ui\Assets`, which reads the family asset manifest from hel.ink (cached for five minutes, with a bundled copy as fallback) and gives each asset an integrity hash.
- A static checks workflow (`composer validate`, `php -l` on PHP 8.3), `SECURITY.md`, issue templates and the canonical HOP family table with a CI check.

## [0.1.0] - 2026-10-28

### Added

- First version of the shared package: `<x-hop::pill />`, `<x-hop::nav-items />` and `<x-hop::badge />`, and `Hop\Ui\Apps`, which reads the app list from `config/hop.php`. This version was not tagged.
