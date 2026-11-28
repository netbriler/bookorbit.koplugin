# BookOrbit KOReader Plugin — Second Brain fork

> This is a modified version of BookOrbit and is not an official BookOrbit release.
> Modified on 2026-11-28 from BookOrbit KOReader plugin 1.7.0 (BookOrbit v3.4.0).
> Original project: <https://github.com/bookorbit/bookorbit>

## What this fork changes

- A persistent connection file, `koreader/settings/bookorbit_server.lua`, read on every start (copy it over SSH):

  ```lua
  return {
      server_url = "https://example.com/secret-path",
      token = "...",
      cf_access_client_id = "...",     -- optional: Cloudflare Access service token
      cf_access_client_secret = "...",
  }
  ```

- Requests authenticate with `Authorization: Bearer <token>` instead of the username and md5 password, and carry
  `CF-Access-Client-Id` / `CF-Access-Client-Secret` when the service token is set. Without the file the plugin logs
  in as before.
- A full sync also scans KOReader's home folder and, on a Kindle, /mnt/us/documents, and sends every book file
  (KFX and AZW included even when KOReader cannot open them), opened or not; titles and authors come from the
  Kindle's own catalog (/var/local/cc.db) when it has the file (title and authors from the
  CoverBrowser cache, else the file name), so the whole library reaches the server, not only books with statistics.
- The upstream mirror sync workflow is removed, so the fork is never overwritten.

---

# BookOrbit KOReader Plugin

This repository is the automated distribution mirror for the BookOrbit KOReader plugin. Its purpose is to make the plugin available as a standalone distribution and discoverable by KOReader plugin catalogs such as [Storefront](https://github.com/ultimatejimmy/storefront.koplugin) and [Appstore](https://github.com/omer-faruq/appstore.koplugin).

The source of truth is the [BookOrbit repository](https://github.com/bookorbit/bookorbit). Plugin code is developed and reviewed there; do not submit plugin implementation changes to this distribution mirror.

## Installation

### Recommended: BookOrbit UI

Use the BookOrbit web UI to download a pre-configured plugin. This package includes your BookOrbit server configuration, making it the preferred and simplest installation method.

### Alternative: Manual installation

Download `bookorbit.koplugin.zip` from the latest GitHub Release, extract it, and copy `bookorbit.koplugin/` into your KOReader `plugins/` directory. Restart KOReader, then configure the BookOrbit server and login from **Tools > BookOrbit**.

### Alternative: Storefront

If you have [Storefront](https://github.com/ultimatejimmy/storefront.koplugin) installed in KOReader, look for the BookOrbit plugin in its plugin catalog and install it from there.

## Automated synchronization

A GitHub Actions workflow checks the latest **published BookOrbit release** every six hours and can also be run manually. It never packages plugin code directly from the actively developed `main` branch. Instead, it checks out BookOrbit's immutable release tag and compares that released plugin with the copy in this repository.

When a published BookOrbit release contains plugin changes, the workflow:

1. Reads `PLUGIN_VERSION` from the released plugin's `main.lua`.
2. Refuses to publish if that plugin version already has a release tag here, requiring `PLUGIN_VERSION` to be bumped before the next BookOrbit release.
3. Runs the complete KOReader Lua test suite from the same BookOrbit release with Lua 5.1.
4. Copies the released generic plugin source into this repository.
5. Verifies that no embedded BookOrbit configuration or credentials are present.
6. Builds `bookorbit.koplugin.zip` with `bookorbit.koplugin/` as the archive root.
7. Commits the synchronized source and creates the matching `vX.Y.Z` GitHub Release with the ZIP attached.

If a new BookOrbit release does not change the KOReader plugin, the workflow exits without creating a plugin release.

## License

BookOrbit is distributed under the GNU Affero General Public License v3.0. See [LICENSE](LICENSE).

<img width="480" height="638" alt="1- List (Small)" src="https://github.com/user-attachments/assets/68e79bce-d8b6-4c7a-90d6-59e663fa2f74" />

<img width="480" height="638" alt="2- Readme (Small)" src="https://github.com/user-attachments/assets/c2fbe6e6-b01c-4912-8914-0ee22b9f9784" />

<img width="480" height="638" alt="3- Release-Notes (Small)" src="https://github.com/user-attachments/assets/521996f3-1975-470e-994a-c365f97c1eef" />

<img width="480" height="638" alt="4- Version Tags (Small)" src="https://github.com/user-attachments/assets/c38070fc-8d77-4b1f-a814-4cb6f4786d52" />



