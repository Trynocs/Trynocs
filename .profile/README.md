# GitHub profile configuration

Edit the root `profile.json` to change the Trynocs profile. The Projects section uses `projects.cards`: keep each `id` stable for its SVG filenames, set its title, description and link, and set `repoUrl` to a matching public repository to display its star count. The profile's public repo data is refreshed by the **Refresh profile** workflow using the standard Actions token.

The bundled renderer, asset versioning helper and custom-project patch were adapted from [f1shyondrugs/f1shyondrugs](https://github.com/f1shyondrugs/f1shyondrugs/tree/cf71bac8c1564ab73ecbb3b5c95b9073d0c8f452/.profile), based on [Expressive Profile](https://github.com/metawka/expressive-profile) at upstream revision `0dacdd6b4cd8d649b71ace733afbfe1b92649955`. See `licenses/` for the bundled notices. The patch documents the reference's core custom-card changes.

## Icons

`icons.json` must contain every icon the renderer or `profile.json` refers to: an unknown name is skipped without an error and leaves an empty space. The renderer itself needs the GitHub Octicons stored as `brand:oct-*` (MIT, from [`@primer/octicons`](https://github.com/primer/octicons)) for section headings, card arrows, stars, stats and streak. The Java glyph (`brand:java`) comes from [Devicon](https://github.com/devicons/devicon) (MIT).
