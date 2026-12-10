If your agent cannot use an MCP connector, each later step that names a tool says what the person
does instead, on the dashboard at <https://meridian.localhost>.

## 7. Bring in the ECB's reference rates

**Agent,** with the person's yes to the plugin's role. plugin-ecb records the European Central
Bank's euro reference rates. It needs no key and no account.

```bash
[ -d plugin-ecb ] || git clone --quiet --depth 1 --branch v0.7.0 https://github.com/open-meridian/plugin-ecb.git
meridian plugin list
```

Unless `Versions:` lists `ecb 0.7.0`, upload it. It builds the image with Docker:

```bash
meridian plugin upload --dir plugin-ecb
```

Unless `Launches:` lists `ecb  ecb 0.7.0  launched`, tell the person it asks for one role, `data`,
which records a vendor's data in the deployment, and wait for their yes. Then:

```bash
meridian plugin launch ecb 0.7.0 --instance ecb --yes
```

**Check:** `meridian plugin list` lists `ecb  ecb 0.7.0  launched`.
