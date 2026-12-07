# keelscan-cli

Send captures of your signed-in app to [Keelscan](https://keelscan.com) from CI, and fail the build when a run adds a finding you care about.

Your end-to-end tests already sign in to your app. Record what they do as a HAR file, one per test account, and Keelscan checks the signed-in part of your app on every run: secrets in the traffic, session tokens, cookie flags, the sign-in flow and, with two accounts, whether one account can reach the other's data.

You need a Keelscan plan with session scans (Solo and up) and an API token from your [account page](https://keelscan.com/account). Full guide: [Send captures from CI](https://keelscan.com/docs/captures-from-ci).

## GitHub Action

```yaml
- name: End-to-end tests (record captures/a.har and captures/b.har)
  run: npx playwright test

- uses: Keelscan/keelscan-cli@v1
  with:
    token: ${{ secrets.KEELSCAN_TOKEN }}
    app: app.example.com
    captures: captures/a.har captures/b.har
    names: Alice,Bob
    fail-on: cross-account
```

| Input | Default | |
|---|---|---|
| `token` | | API token, from a secret |
| `app` | | Your app's address |
| `captures` | | One HAR file, or two (one per account), separated by spaces |
| `names` | | Two account names, comma-separated, shown in the report |
| `fail-on` | `none` | `none`, `new`, `high`, `critical` or `cross-account` |
| `wait` | `true` | Wait for the scan and write the job summary |
| `delete` | `true` | Delete the capture files after the upload |
| `timeout` | `600` | Seconds to wait for the scan |

Outputs: `scan-id`, `report`, `grade`.

The action downloads the release binary for the runner (Linux and macOS, x64 and arm64), checks it against the release's `SHA256SUMS` and verifies its build provenance with `gh attestation verify` before running it.

## Command line

Download a binary from [Releases](https://github.com/Keelscan/keelscan-cli/releases), or build it with `cargo build --release`.

```sh
export KEELSCAN_TOKEN=...   # from a CI secret; never passed as an argument
keelscan upload captures/a.har captures/b.har --app app.example.com \
  --names Alice,Bob --wait --fail-on cross-account --delete
```

Exit codes: `0` done, `1` the scan added a finding that matches `--fail-on`, `2` an error.

"New" means not in your previous capture of the same app. On the first capture of an app every finding counts as new. Rules you set aside as "Not an issue" never fail the build.

## What is sent

Only the capture files you name, to `https://keelscan.com/api/v1/captures`, with your token. Keelscan keeps them in memory while it scans them and then deletes them; the report keeps the findings with secret values masked. A HAR holds your test accounts' sessions: use test accounts only, and do not keep captures as build artifacts.

## License

AGPL-3.0-only.
