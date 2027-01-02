# Connex Home theme for Home Assistant

A theme for Home Assistant: teal controls, rounder
cards, and a band of squiggles along the bottom of each dashboard. It has a
light and a dark mode, and works on any Home Assistant.

| Light | Dark |
|---|---|
| ![Light mode](images/light.png) | ![Dark mode](images/dark.png) |
| ![Light mode, bottom of a dashboard](images/light-band.png) | ![Dark mode, bottom of a dashboard](images/dark-band.png) |

The file holds two themes:

- **Connex Home**: squiggles and the Connex Home logo along the bottom.
- **Connex Home (no logo)**: the same, with the squiggles only.

## Install

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=connex-home&repository=connex-home-theme&category=theme)

Press the button to open this theme in your Home Assistant's Marketplace,
then install it. Or, in Settings > Marketplace, add this repository as a
custom repository of type *Theme*.

By hand: copy `themes/connex-home.yaml` into the `themes` folder of your
Home Assistant configuration and make sure `configuration.yaml` has:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

Then run the `frontend.reload_themes` action and pick the theme in your
profile.

## Ownership and licence

This code is owned and maintained by Connex Home. Copyright (c) 2026 Connex Home.

It's under the [MIT licence](LICENSE): you may use, change and share it, as long as
you keep the copyright notice.

The Connex Home name and logo are trademarks of Connex Home. The licence gives no
right to use them as your own branding: if you publish a changed version, take the
logo out.
