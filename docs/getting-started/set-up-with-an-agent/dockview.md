# Set up the Dockview integration

This page stands up, on your own machine, a development deployment of Open Meridian with
[Dockview](https://github.com/open-meridian/dockview/tree/open-meridian)'s panel layouts running as
one of its plugins, the desk: a blotter of orders, placements and fills, positions, a watchlist, a
price chart and an instrument picker, in panels you dock, tab and float. It is read-only and places
no order. The data is your deployment's own: reference rates from the European Central Bank, and
plugin-truefx's sample data, which is made up, for the chart's bars.

Give a coding agent this page's address. It runs the steps marked **Agent** and hands you each step
marked **You**.

--8<-- "requirements.md"

--8<-- "set-up-a-development-deployment.md"

--8<-- "bring-in-the-ecb-reference-rates.md"

## 8. Bring in TrueFX's prices and bars

**Agent,** with the person's yes to the plugin's role. plugin-truefx records TrueFX's FX prices,
and each pair's day as a bar. It needs no key and no account. Leave its one secret setting, a
TrueFX username, empty.

```bash
[ -d plugin-truefx ] || git clone --quiet --depth 1 --branch v0.8.0 https://github.com/open-meridian/plugin-truefx.git
meridian plugin list
```

Unless `Versions:` lists `truefx 0.8.0`, upload it:

```bash
meridian plugin upload --dir plugin-truefx
```

Unless `Launches:` lists `truefx  truefx 0.8.0  launched`, tell the person it asks for one role,
`data`, which records a vendor's data in the deployment, and wait for their yes. Then:

```bash
meridian plugin launch truefx 0.8.0 --instance truefx --yes
```

**Check:** `meridian plugin list` lists `truefx  truefx 0.8.0  launched`.

## 9. Switch on plugin-truefx's sample data

**Agent.** On a development deployment, plugin-truefx offers sample data: a made-up feed and the
history files it carries, in place of TrueFX, so the chart has bars at once. Read the settings with
`dashboard__read_plugin_settings` for `truefx`, then call `dashboard__set_plugin_settings` with
`plugin_instance_id` `truefx`, `value` `{"sample_data": true}`, `against_updated_at_ns` as read,
and a note saying why. With no MCP connection, the person does it: **Manage** on `truefx`,
**Settings**, **Sample data** on, a note, **Save**.

**Check:** `dashboard__read_plugin_settings` for `truefx` shows `sample_data` true.

## 10. Get the integration

**Agent.**

```bash
[ -d dockview ] || git clone --quiet --depth 1 --branch open-meridian https://github.com/open-meridian/dockview.git
sed -n 's/^version = "\(.*\)"/\1/p' dockview/open-meridian/plugin/pyproject.toml
```

**Check:** it prints `0.3.0`.

## 11. Build its front end

**Agent.** This builds the desk's front end into the plugin, inside Docker. It takes a few
minutes.

```bash
dockview/open-meridian/ci/frontend.sh
```

**Check:** it ends `frontend: built into open-meridian/plugin/web`, and
`dockview/open-meridian/plugin/web/index.html` exists. Skip the step when that file does.

## 12. Upload and launch it

**Agent,** with the person's yes to the plugin's role.

```bash
meridian plugin list
```

Unless `Versions:` lists `desk 0.3.0`, upload it:

```bash
meridian plugin upload --dir dockview/open-meridian/plugin
```

Unless `Launches:` lists `desk  desk 0.3.0  launched`, tell the person it asks for one role,
`reporting`, which reads the book, the lake and the master and records nothing. Wait for their yes,
then:

```bash
meridian plugin launch desk 0.3.0 --instance desk --yes
```

**Check:** `meridian plugin list` lists `desk  desk 0.3.0  launched`.

## 13. License the datasets and give yourself access

**You.** The licence is yours to decide, and no tool changes who holds access. In the dashboard
at <https://meridian.localhost>, open **Settings**, the gear at the top right.

1. **Data sources**, **Datasets**: on `ecb:ecb_fx`, then on `truefx:daily`, choose **Licence**.
   Hover its vendor to read the terms as the plugin describes them, tick what they allow, add a
   note, and **Save**.
2. **Access groups**, **+ Add**: name it `Desk read`, set **Read** on `desk`'s row, `reporting`,
   and choose **Create**.
3. **Permissions**, **+ Add**: **User group** *Deployment admins*, **On accounts** *All accounts*,
   **Access** *Desk read*, and choose **Grant**.

**Check (agent):** at least 30 seconds after the grant, this prints a link and exits 0:

```bash
meridian plugin open --instance desk --level view
```

## 14. Entitle the desk to the datasets

**Agent.** For each of `ecb:ecb_fx` and `truefx:daily`, call `dashboard__set_dataset_entitlement`
with that `dataset`, `instance` `desk`, `allowed` true and a note saying why. With no MCP
connection, the person does it: on **Data sources**, each dataset's **Entitle**, instance `desk`, a
note, **Save**.

**Check:** `dashboard__list_datasets` lists `desk` among the `entitlements` of both.

## 15. See the data

**Agent.** Call `desk__read_instrument` with `query` `EUR/USD`. Pass the pair it finds, its
`base` and `quote`, to `desk__read_latest_price` and to `desk__read_bars`.

**Check:** the pair is found, the latest price comes with its time and dataset, and there are
bars. With no MCP connection, go on to the person's check.

**You.** Open the link `meridian plugin open --instance desk --level view` prints, or choose
**View** on `desk` on the dashboard's home. Pick `EUR/USD`: the watchlist shows its latest price
with its time, and the chart its daily bars. The blotter and positions are empty until an account
you may read holds orders.

## If something is not right

Each panel that cannot read says why rather than showing an empty table:

| It says | Do |
|---|---|
| Refused: This plugin is not entitled to … | Step 14. |
| The deployment's master holds nothing for EUR/USD … | Step 14, then wait a few minutes after steps 7 and 8. |
| No bars | Step 9; the chart asks again every 30 seconds. |

For anything else, see [Troubleshoot an install](../../how-to/troubleshoot-install.md), and the
integration's own [README](https://github.com/open-meridian/dockview/tree/open-meridian#run-it-against-your-deployment).

Dockview is licensed under MIT, and OpenAlgo Charts, which draws the chart, under Apache-2.0. TrueFX is
a trademark of Integral Development Corp. This integration is not affiliated with or endorsed by
Dockview's authors, OpenAlgo, TrueFX or Integral. It is not affiliated with or endorsed by the European
Central Bank.
