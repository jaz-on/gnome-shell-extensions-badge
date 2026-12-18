# gnome-shell-extensions-badge

> [!IMPORTANT]
> **This fork is an unofficial proposal, not an approved badge. Please don't use these variants until the GNOME Foundation has approved them.** It adds a dark variant and a slightly higher-contrast light variant of the official badge, answering [andyholmes/gnome-shell-extensions-badge#1](https://github.com/andyholmes/gnome-shell-extensions-badge/issues/1). Nothing else from the original logo has changed.

| Original | Light, higher contrast | Dark |
|---|---|---|
| <img src="get-it-on-ego.png" alt="Get it on GNOME Extensions (original)" width="228"> | <img src="get-it-on-ego-light.png" alt="Get it on GNOME Extensions (light proposal)" width="228"> | <img src="get-it-on-ego-dark.png" alt="Get it on GNOME Extensions (dark proposal)" width="228"> |

Why a dark variant: a page can show a different image to readers using a dark theme, with `<picture>` and [`prefers-color-scheme`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme). It works on any website, and [GitHub supports it in Markdown](https://github.blog/changelog/2022-08-15-specify-theme-context-for-images-in-markdown-ga/), so a README badge can match the reader's theme:

```html
<a href="https://extensions.gnome.org/extension/YOUR-ID/YOUR-EXTENSION/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="get-it-on-ego-dark.svg">
    <img src="get-it-on-ego-light.svg" alt="Get it on GNOME Extensions" height="100">
  </picture>
</a>
```

As a proof of concept, it runs on the repo of my extension [TrackerWasher](https://github.com/jaz-on/trackerwasher#install).

| GitHub light theme | GitHub dark theme |
|---|---|
| <img src="screenshots/trackerwasher-readme-light.png" alt="TrackerWasher README in GitHub's light theme, showing the light badge" width="400"> | <img src="screenshots/trackerwasher-readme-dark.png" alt="TrackerWasher README in GitHub's dark theme, showing the dark badge" width="400"> |

What changed:

- **Dark** (`get-it-on-ego-dark.svg`): black background, white wordmark (the logo guidelines allow black or white depending on the background), “Get it on” in `#c0bfbc`.
- **Light** (`get-it-on-ego-light.svg`): “Get it on” from `#7b7979` to `#767676` (4.5:1 on white), border from `#a6a6a6` to `#949494` (3:1 against a white page).
- **Both**: a 0.8 stroke on “EXTENSIONS”, whose thin strokes almost vanish at README sizes.

All text passes WCAG AA, checked with [This hue shall pass](https://thishueshallpass.clearleft.com/?colors=ffffff,000000,767676,949494,4a86cf,c0bfbc), from Clearleft. Designed in Penpot, source files available on request.

The GNOME logo and GNOME name are registered trademarks or trademarks of GNOME Foundation in the United States or other countries.

<details>
<summary>Original README</summary>

**NOTE:** Official badge now available @ https://gitlab.gnome.org/Teams/Engagement/marketing-design/issues/3 designed by Caroline Henriksen (give it a 👍)

[<img src="https://github.com/andyholmes/gnome-shell-extensions-badge/raw/master/get-it-on-ego.png">](https://github.com/andyholmes/gnome-shell-extensions-badge/)

Logo and fonts are important when using GNOME trademarks, so please don't distribute changes without obtaining permission from the GNOME Foundation (it's really easy and they're very nice).

</details>
