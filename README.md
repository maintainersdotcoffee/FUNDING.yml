# FUNDING.yml

Add a [sponsorship button in repositories](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/displaying-a-sponsor-button-in-your-repository) to advertise that coffee orders can be received with [Maintainers Coffee](https://maintainers.coffee).

**Requirements**:

- Sponsorships toggled "on" from general feature settings for individual GitHub repositories
- Account connected and shipping details added to a Maintainers Coffee profile
- Committed a [`FUNDING.yml`](https://github.com/maintainersdotcoffee/FUNDING.yml/blob/main/.github/FUNDING.yml) file as metadata with contents including the connected username:

```yaml
custom:
  - https://maintainers.coffee/github/username
```

Keep your existing sponsorship entries. If you already have a `custom` list, add your coffee link to it rather than replacing the list.

## README badge

[![Send me coffee](badges/send-me-coffee.svg)](https://maintainers.coffee/github/theorderingmachine)

To add one to your README, copy this Markdown and replace `username` with your connected GitHub username. The image URL stays the same for everyone; the link around it is yours.

```markdown
[![Send me coffee](https://raw.githubusercontent.com/maintainersdotcoffee/FUNDING.yml/main/badges/send-me-coffee.svg)](https://maintainers.coffee/github/username)
```

You can also [download the SVG](badges/send-me-coffee.svg), keep a copy in your repo, and use a relative path for the image. Or use a plain `[Send me coffee](https://maintainers.coffee/github/username)` link. The badge works without GitHub's Sponsor button and can sit alongside your other ways to support the project.
