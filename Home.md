# Garage UI user guide

Garage UI is an unofficial browser console for Garage, the S3-compatible object store. Use it to manage storage, access, and cluster operations without giving the browser your Garage admin token.

The React interface is bundled into the Rust server. A production deployment serves the UI and API from one process and port; it needs neither a separate frontend service nor a browser CDN.

The current development version is **20261014.2**, an unpublished draft. Build from the source you intend to run; a draft release does not establish that later source changes are included. Garage **v2.3.0 or newer** is required for writes. Compatibility has been exercised with v2.3.0 and v2.4.1.

## Start here

1. [Get the UI running](https://github.com/xjoker/garage-ui/wiki/Getting-started), connect it to Garage, and create your first administrator.
2. [Create a bucket](https://github.com/xjoker/garage-ui/wiki/Buckets) and [grant an S3 key access](https://github.com/xjoker/garage-ui/wiki/Keys-and-permissions).
3. [Browse and upload objects](https://github.com/xjoker/garage-ui/wiki/Objects), then [preview, download, or share them](https://github.com/xjoker/garage-ui/wiki/Downloads-and-sharing).

If someone has already deployed the UI, ask them for its address and a local UI account. Start at [Users and authentication](https://github.com/xjoker/garage-ui/wiki/Users-and-authentication); a Garage S3 key is not a UI login.

## Everyday work

| Task | Guide |
|---|---|
| Choose server settings and secret files | [Configuration](https://github.com/xjoker/garage-ui/wiki/Configuration) |
| Run containers, use Helm, or preserve state | [Deployment](https://github.com/xjoker/garage-ui/wiki/Deployment) |
| Set aliases, quotas, CORS, retention, and incomplete-upload cleanup | [Buckets](https://github.com/xjoker/garage-ui/wiki/Buckets) |
| Manage S3 credentials and bucket grants | [Keys and permissions](https://github.com/xjoker/garage-ui/wiki/Keys-and-permissions) |
| Issue scoped Garage admin tokens | [Admin tokens](https://github.com/xjoker/garage-ui/wiki/Admin-tokens) |
| Inspect health, nodes, and staged layouts | [Cluster and layout](https://github.com/xjoker/garage-ui/wiki/Cluster-and-layout) |
| Run repairs, inspect workers, and handle block errors | [Maintenance](https://github.com/xjoker/garage-ui/wiki/Maintenance) |
| Investigate activity and export records | [Audit](https://github.com/xjoker/garage-ui/wiki/Audit) |
| Change language, theme, and use keyboard navigation | [Appearance and accessibility](https://github.com/xjoker/garage-ui/wiki/Appearance-and-accessibility) |
| Resolve startup, login, and storage failures | [Troubleshooting](https://github.com/xjoker/garage-ui/wiki/Troubleshooting) |
| Build, verify, and contribute changes | [Contributing](https://github.com/xjoker/garage-ui/wiki/Contributing) |

## What lives where

Garage holds objects, buckets, S3 keys, Garage admin tokens, and cluster metadata. Garage UI has its own SQLite database for UI users, sessions, audit records, ZIP download tokens, and selected bucket-key bindings. Preserve the UI data directory as well as your independent Garage backups. See [Deployment](https://github.com/xjoker/garage-ui/wiki/Deployment#back-up-and-restore-ui-state).

This guide describes implemented behavior. The repository's [working specifications](https://github.com/xjoker/garage-ui/tree/dev/docs) describe requirements and acceptance targets; they are not a completed-feature checklist.
