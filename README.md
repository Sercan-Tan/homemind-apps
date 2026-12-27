# HomeMind Apps

Home Assistant App (Add-on) repository for **HomeMind**, a self-hosted natural-language smart home assistant integrated with Home Assistant.

- **Current version:** `1.0.0` (`aarch64` and `amd64`)
- **Documentation & first-run guide:** [homemind/DOCS.md](homemind/DOCS.md)
- **Changelog:** [homemind/CHANGELOG.md](homemind/CHANGELOG.md)

## Installation (Private GHCR Images)

1. Create a GitHub **Personal Access Token (classic)** with only the `read:packages` scope.
2. In Home Assistant, enable **Advanced Mode** in your **Profile**.
3. Go to **Settings → Apps → App Store → ⋮ → Registries → Add Registry**:
   - **Registry:** `ghcr.io`
   - **Username:** `Sercan-Tan`
   - **Password:** `<your read:packages classic PAT>`
4. Go to **Settings → Apps → App Store → ⋮ → Repositories** and add:
   `https://github.com/Sercan-Tan/homemind-apps`
5. Install **HomeMind**, start it, and check the **Log** tab for the generated initial administrator password (if not configured in options).
6. Open the **Documentation** tab in Home Assistant or [homemind/DOCS.md](homemind/DOCS.md) for setup, Home Assistant/AI provider configuration, privacy details, and example commands.
