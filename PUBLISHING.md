# Publishing

The theme is published to two registries:

- **Visual Studio Marketplace** – used by VS Code.
- **Open VSX** – used by VSCodium, Cursor, Windsurf, Gitpod, Eclipse Theia and other VS Code forks.

Both use the same `.vsix` package and the publisher/namespace `oribits`.

## One-time setup

### Visual Studio Marketplace

Already set up: publisher `oribits`. You need a Personal Access Token from Azure DevOps with the
**Marketplace → Manage** scope. Store it in the `VSCE_PAT` environment variable.

### Open VSX

1. Sign in at <https://open-vsx.org> with GitHub.
2. Accept the **Eclipse Foundation Open VSX Publisher Agreement**: open your profile and
   follow the prompt there. It needs an Eclipse account linked to the same GitHub account.
3. Create an access token at <https://open-vsx.org/user-settings/tokens>. Store it in the
   `OVSX_PAT` environment variable.
4. Create the namespace (once):

   ```sh
   npx ovsx create-namespace oribits
   ```

5. Optional but recommended: claim ownership of the namespace so the extension shows as verified.
   Open an issue at <https://github.com/EclipseFdn/open-vsx.org/issues> using the
   "Claim namespace ownership" template.

## Each release

1. Update `version` in `package.json` and add an entry to `CHANGELOG.md`.
2. Commit and push, so the README images (served from GitHub) are up to date.
3. Publish:

   ```sh
   npm run publish:marketplace   # reads VSCE_PAT
   npm run publish:openvsx       # reads OVSX_PAT
   ```

   Each command builds the package itself. To build a `.vsix` only, for testing or a manual
   upload, run `npm run package`.

4. Tag the release: `git tag v<version> && git push --tags`.

## Checks

- Marketplace: <https://marketplace.visualstudio.com/items?itemName=oribits.vs-classic-ori>
- Open VSX: <https://open-vsx.org/extension/oribits/vs-classic-ori>
