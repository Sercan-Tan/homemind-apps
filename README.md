# HomeMind Apps

Home Assistant App (Add-on) repository for **HomeMind**.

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
