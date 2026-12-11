# Set up the FINOS Workspace integration

This page stands up, on your own machine, a development deployment of Open Meridian with
[FINOS Workspace](https://github.com/open-meridian/finos-workspace/tree/open-meridian)'s dashboards
running as one of its plugins. Its **Open Meridian** app shows the reference rates your deployment
records from the European Central Bank, each with its business date, and looks up an instrument
in your deployment's master. The data is your deployment's own.

Give a coding agent this page's address. It runs the steps marked **Agent** and hands you each step
marked **You**.

--8<-- "requirements.md"

--8<-- "set-up-a-development-deployment.md"

--8<-- "bring-in-the-ecb-reference-rates.md"

## 8. Get the integration

**Agent.**

```bash
[ -d finos-workspace ] || git clone --quiet --depth 1 --branch workspace-v0.7.2 https://github.com/open-meridian/finos-workspace.git
sed -n 's/^version = "\(.*\)"/\1/p' finos-workspace/open-meridian/plugin/pyproject.toml
```

**Check:** it prints `0.7.2`.

## 9. Build its front end

**Agent.** This builds Workspace's front end into the plugin, inside Docker. It takes several
minutes.

```bash
finos-workspace/open-meridian/ci/frontend.sh
```

**Check:** it ends `frontend: built into open-meridian/plugin/web`, and
`finos-workspace/open-meridian/plugin/web/index.html` exists. Skip the step when that file does.

## 10. Upload and launch it

**Agent,** with the person's yes to the plugin's roles.

```bash
meridian plugin list
```

Unless `Versions:` lists `workspace 0.7.2`, upload it:

```bash
meridian plugin upload --dir finos-workspace/open-meridian/plugin
```

Unless `Launches:` lists `workspace  workspace 0.7.2  launched`, tell the person it asks for two
roles, both reading and neither recording anything: `reporting`, for the deployment's own view of
the rates and the instrument lookup, and `signal`, for the reads by source. Wait for their yes,
then:

```bash
meridian plugin launch workspace 0.7.2 --instance workspace --yes
```

**Check:** `meridian plugin list` lists `workspace  workspace 0.7.2  launched`.

## 11. License the dataset and give yourself access

**You.** The licence is yours to decide, and no tool changes who holds access. In the dashboard
at <https://meridian.localhost>, open **Settings**, the gear at the top right.

1. **Data sources**, **Datasets**: on `ecb:ecb_fx`, choose **Licence**. Hover its vendor to read
   the ECB's terms as the plugin describes them, tick what they allow, add a note, and **Save**.
2. **Access groups**, **+ Add**: name it `Workspace read`, set **Read** on both of `workspace`'s
   rows, `reporting` and `signal`, and choose **Create**.
3. **Permissions**, **+ Add**: **User group** *Deployment admins*, **On accounts** *All accounts*,
   **Access** *Workspace read*, and choose **Grant**.

**Check (agent):** at least 30 seconds after the grant, this prints a link and exits 0:

```bash
meridian plugin open --instance workspace --level view
```

## 12. Entitle the plugin to the dataset

**Agent.** Call `dashboard__set_dataset_entitlement` with `dataset` `ecb:ecb_fx`, `instance`
`workspace`, `allowed` true and a note saying why. With no MCP connection, the person does it: on
**Data sources**, `ecb:ecb_fx`, **Entitle**, instance `workspace`, a note, **Save**.

**Check:** `dashboard__list_datasets` lists `workspace` among `ecb:ecb_fx`'s `entitlements`.

## 13. See the data

**Agent.** Call `workspace__read_fx_rates`.

**Check:** its `rates` hold the euro in other currencies, `EUR/USD` among them, each with its
business date. plugin-ecb reads the ECB as soon as it is launched; until its rates are recorded,
the answer says the lake holds no reference rate yet. With no MCP connection, go on to the
person's check.

**You.** Open the link `meridian plugin open --instance workspace --level view` prints, or choose
**View** on `workspace` on the dashboard's home. On its **Apps** page, choose **Open Meridian**:
its rates table and chart show the rates, and the instrument lookup finds `EUR/USD`.

## If something is not right

Each widget that cannot read says why rather than showing an empty table:

| It says | Do |
|---|---|
| Refused: This plugin is not entitled to … | Step 12. |
| The lake holds no reference rate yet. | Step 7's check; then read again a few minutes later. |
| A source's folder, or the Open Meridian folder, is missing | Step 11: the access group needs `Read` on both roles. A source's folder also needs step 12. |

For anything else, see [Troubleshoot an install](../../how-to/troubleshoot-install.md), and the
integration's own [README](https://github.com/open-meridian/finos-workspace/tree/open-meridian#running-it-with-open-meridian).

FINOS Workspace is licensed under Apache-2.0. This integration is not affiliated with or endorsed
by FINOS or the Linux Foundation. It is not affiliated with or endorsed by the European Central Bank.
