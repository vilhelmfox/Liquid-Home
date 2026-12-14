<div align="center">
  <img src="custom_components/liquid_home/frontend/logo.png" alt="Liquid Home" width="128" height="128" />
  <h1>Liquid Home</h1>
  <p>Glass-style dashboard for iPad Air 1 and other screens, powered by Home Assistant.</p>
</div>

# Liquid Home 2.3.0

## Design in 2.3.0

Liquid Home now uses a **Braun / Dieter Rams–inspired editorial interface** by default. The dashboard code has been updated on the `main` branch, not merely illustrated.

- **Matte surfaces:** `#F3F2EE` main background, `#FFFFFF` tiles, `#181818` text, orange `#EA580C` active controls and thin 1px borders.
- **Simple layout:** a balanced two-column, three-row instrument panel rather than a three-column feature-card row. Eight pages of six tiles remain supported, and device interactions are unchanged.
- **No glassmorphism:** the dashboard no longer shows glowing panels, translucent glass cards, color gradients, backdrop blur or circular gauges. The screensaver clock is high-contrast, monochrome and tabular.
- **Motion:** subtle press and notification transitions, optimized for iOS 12. Reduced-motion system preferences are supported. Entity polling does not re-run tile animations.
- **Custom CSS:** open the iPad's ⚙ Settings to preview, save or reset CSS (up to 16 KB). CSS is stored locally on that iPad under `liquid_home_user_css`. You can also send custom CSS from the paired phone editor; it is applied to the iPad's local stylesheet.
- **Separated styling:** `frontend/braun.css` styles the tablet; `frontend/studio.css` styles the phone editor. Both can be modified independently without changing the HA integration's device controls.

The existing dashboard configuration and pages are preserved during update. An existing custom CSS override will take precedence over the new theme. To return to the default Braun style, choose **Reset CSS** in the iPad Settings.

## Fixes in 2.2.1
- **Fixed iPad Settings:** connected all previously missing handlers for the settings gear, close button, language, wallpaper/photo, timeout, screensaver tap, page management, notification rules and phone editor. These buttons were present in 2.2.0 but not functional.
- **Fixed English default language:** replaced legacy hard-coded Danish status messages and instructions on the iPad and phone with English. The Danish translation remains available when explicitly chosen.
- **Regression check:** GitHub Actions now checks that all iPad Settings controls have handlers and that no Apply button has been reintroduced for live sliders.

## What's new in 2.2.0
- **Settings directly on the iPad:** tap the gear icon to change language, wallpapers and photos, screensaver timeout and tap behavior, add/rename/delete dashboard pages and manage notifications. Hold the screensaver to access settings without leaving it. **Dashboard tile types, Home Assistant entity assignments, icons and tile contents are still configured on the phone.**
- **18 languages throughout the main interface:** English by default; local translations for setup, wizard, device categories, icons, settings, pages, notifications and clock dates. Home Assistant entity names and user-entered labels remain unchanged. Some diagnostic text from Home Assistant itself is not translated.
- **No Apply button for sliders:** curtains, light brightness/color, music volume and other adjustable controls send updates while you move the slider, with throttling and the last position sent on release. The control responds immediately; the physical device's speed depends on its motor and Home Assistant integration.
- **Smoother old-iPad experience:** the dashboard does not redraw on status polling, and blur and animations are restrained for iOS 12. The iPad settings panel scrolls, while the dashboard remains fixed.

## Previously added in 2.1.0
- **Multiple dashboard pages**: up to eight pages, six tiles on each. Switch using the arrows on the iPad. Add, rename or delete pages from the paired phone editor.
- **Material Symbols**: searchable catalog of **4,304** icon names sourced from Google's official Material Symbols Outlined codepoints. Pick any icon for a tile. The editor uses the Google Fonts stylesheet to render these; the iPad retains an emoji fallback if fonts do not load.
- **More tile styling**: choose an accent/border color and an icon size per tile.
- **Languages**: English is the default. Choose from 18 languages in the phone editor. Main configuration labels and iPad prompts have translations; some advanced explanations still fall back to English.
- **Devices**: lights, switches, fans, blinds, speakers, sensors, thermostats, vacuum cleaners, humidifiers, water heaters, scenes, scripts, automations, buttons, numeric controls, selections, valves, remotes, and view-only cameras. Some options depend on what the Home Assistant integration exposes.
- **Branding**: the blue house logo appears on GitHub, in the Home Assistant integration's `brand/` directory, in the iPad header, and in the phone editor. **It is removed from the screensaver.**

## Installation

1. In HACS, add `https://github.com/vilhelmfox/Liquid-Home` as a custom **Integration** repository if not already added.
2. Download or redownload the **main** branch through HACS, then restart Home Assistant.
3. Add Liquid Home under **Settings → Devices & services → Add integration** if not already configured.
4. Open `http://homeassistant.local:8123/liquid_home/index.html?v=210` on your iPad.
5. Scan the QR code with your phone. Enter the pairing code generated in the HA integration's configuration dialog.
6. On the phone, select the language, add pages, customize icons and choose Home Assistant entities. Tap a tile on your iPad while in edit mode, then save it on the phone.
7. Finish edit mode using **✓** on the iPad to operate devices.

Existing six-tile dashboards are migrated to a single page without deleting their settings. Existing widgets remain available.

## Privacy and security

Liquid Home is a **prototype** and is **not security audited**. It uses unencrypted HTTP on local installations, so use it **only on a trusted local network**. Do not expose port 8123 directly to the internet. Long-lived Home Assistant tokens are not sent to the iPad. Features such as remotely unlocking doors, disarming alarms and installing software are intentionally excluded from the kiosk controller.

## Material Symbols attribution

Icon names are derived from Google's [Material Symbols](https://fonts.google.com/icons) (Apache License, Version 2.0). See the [Material Symbols documentation](https://developers.google.com/fonts/docs/material_symbols). The icon font is delivered from Google Fonts when online; the name catalog is bundled locally.

## Compatibility and status

Designed for iPad Air 1 / iOS 12 Safari and current Home Assistant custom integrations. The source code is syntax checked via GitHub Actions but **not yet end-to-end tested** on every listed device type or old iPad. Home Assistant 2026.3+ can use icons shipped in a custom integration's `brand/` directory. Whether the logo appears inside HACS depends on HACS support.

## Troubleshooting

If `/liquid_home/index.html` returns 404, make sure the integration is added under **Devices & services**, not just downloaded from HACS. If devices cannot be listed, authorize the pairing session with the current pairing code on the phone. For failures look under **Settings → System → Logs** for `liquid_home`.
