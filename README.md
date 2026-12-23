# Christmas Theme for Home Assistant

A round, dark Christmas theme with twinkling lights, Christmas balls, stars and a snowy forest.
The sidebar has its own string of lights, a snowman, trees and presents.
Santa flies across the night sky in his red sleigh, pulled by eight reindeer, while the snow falls.
All artwork is inside the theme file, so it needs no extra files or cards.

![The theme on a desktop dashboard](images/desktop.png)

<img src="images/mobile.png" alt="The theme on a phone" width="300">

The screenshots show a mock dashboard.

<!-- ha-marketplace:exclude-start -->
## Installation

Needs Home Assistant 2026.11 or later.

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=AzezSalami&repository=ha-christmas-theme&category=theme)

Click the button, add the repository and install it.
<!-- ha-marketplace:exclude-end -->

## Use the theme

1. Open your profile by clicking your name at the bottom left.
2. Choose **Christmas** under Theme.

If the theme is not in the list, check that `configuration.yaml` has these lines, then restart Home Assistant:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

## Good to know

- The theme is always dark.
- If animations are turned off on your device, Santa, the snow and the lights stand still.
- A dashboard view with its own background picture replaces the garland and the forest on that view.
