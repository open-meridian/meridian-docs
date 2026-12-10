---
name: update-setup-page
description: 'Updates an integration''s setup page under docs/getting-started/set-up-with-an-agent/ from a release of its fork (open-meridian/finos-workspace, open-meridian/dockview, or a later fork at its first release), and opens a meridian-docs pull request. Use when a fork''s plugin version is being released, for requests such as "update the setup page for this release", "the Workspace plugin is now 0.4.0", "add the setup page for this fork".'
---

# Update an integration's setup page

Each fork of an open-source library under `open-meridian` carries an Open Meridian plugin on its
`open-meridian` branch, under `open-meridian/`. Each has one page in these docs that a coding agent
follows to stand up that integration on a development deployment:

| Fork | Page |
|---|---|
| `open-meridian/finos-workspace` | `docs/getting-started/set-up-with-an-agent/finos-workspace.md` |
| `open-meridian/dockview` | `docs/getting-started/set-up-with-an-agent/dockview.md` |

Steps 1 to 7 of every page are two shared files: steps 1 to 6 in
`snippets/set-up-a-development-deployment.md`, which the section's general page
(`docs/getting-started/set-up-with-an-agent/index.md`) includes too, and step 7 in
`snippets/bring-in-the-ecb-reference-rates.md`. This skill changes the released fork's own page,
and a shared file only where the shared steps changed.

You need: the fork's repository and the ref being released (the release's pull request branch, or
`open-meridian`), `git`, `gh` signed in, the `meridian` CLI, and Docker or Python 3.12 for the
build.

## 1. Read the release

Clone the fork at the ref, `--single-branch`, and read:

| What | Where |
|---|---|
| Name and version | `open-meridian/plugin/pyproject.toml`: `[project]` `name` and `version` |
| What changed | `open-meridian/plugin/CHANGELOG.md`, the version's entry |
| Roles | `pyproject.toml`: `[tool.meridian]` `roles` |
| Datasets, settings and grants | `open-meridian/plugin/docs/setup.md`, `pages.md`, `troubleshooting.md` |
| Read tools | `open-meridian/plugin/src/`: each route's `name=` |
| What its CI stands up | `.github/workflows/open-meridian.yml`: `MERIDIAN_CLI_VERSION`, `CHART_VERSION`, and each data plugin's repository and commit; `open-meridian/ci/plugins.sh` (instances, versions) and `open-meridian/ci/e2e.py` (datasets licensed and entitled, settings set, access granted) |
| The front end's build | `open-meridian/ci/frontend.sh` and the line it ends with |

## 2. Map it to the page

Read the page and the shared file first. Change only what the release changed:

- the version in the `sed` check, the `Versions:` and `Launches:` lines and the launch command;
- the roles the launch step names, each with what it does in a few words, from `setup.md`;
- the datasets the licence and entitlement steps name, and the data plugins the page brings in;
- the settings a step sets, and the access group's rows, one per role;
- the read tools the data check calls, and what each answers;
- the troubleshooting rows, from `troubleshooting.md`.

For each data plugin, name the release tag whose tree is the commit the fork's CI pins:

```bash
git ls-remote --tags https://github.com/open-meridian/<plugin>.git
git -C <plugin clone> diff --quiet <tag> <commit> && echo same
```

If no tag matches, stop and say so in the pull request: the page clones a release, never a
commit.

**The shared files** change only when the shared steps did: the chart the fork's CI pins or the
CLI's lowest version (steps 1 to 6), or plugin-ecb's tag (step 7). The chart must be the one `snippets/requirements.md`
names. If the fork's CI pins another chart, stop: moving the docs to a new chart is a docs refresh,
not this skill. A change to a shared file reaches every page that includes it, so read each page
again, and list them in the pull request.

**A fork with no page yet:** copy the nearest page's shape and add the page to `mkdocs.yml`'s nav
under **Set up with an agent**, to the **Worked examples** table in that section's `index.md`,
and to `SETUPS` in
`tools/boundaries_page.py`, which lists it in `llms.txt`.

## 3. Check every command and tool

- Each `meridian` command and flag against `meridian <command> --help` of the CLI version the
  fork's CI pins, and against `docs/api/cli.md`.
- Each core tool against `docs/api/core-tools.md`, and each plugin tool against the plugin's source.
- Each step keeps its shape: who does it (**Agent** or **You**), its commands one to a block, and a
  check saying what to run and what to expect. A step stays safe to run again: it is skipped when
  its check passes.
- A step only a person can do says why: an account or a code from the platform, signing in,
  consenting, giving access, a secret setting, or money. A dataset's licence is the person's to
  decide.

## 4. Keep to the docs' rules

- The current release only: no history of earlier versions.
- What is built only: nothing planned.
- Plain words. No internal names, ticket or decision numbers, and no name of a kind of user, such
  as a trader or an analyst, for a page or a plugin.
- Upstream names only as the library's own, with the page's closing line saying the integration
  is not affiliated with or endorsed by its owners.

## 5. Build and open the pull request

```bash
git checkout -b setup-<fork>-<version> origin/main
mkdocs build --strict
```

Or build with Docker alone, as `README.md` shows. Fix whatever it names until it passes. Then
commit, push and open a draft pull request:

```bash
gh pr create --draft --title "Setup page: <library> integration <version>" --body-file <file>
```

The body says:

- the fork's release: its pull request and version;
- what changed on the page, a line each;
- whether a shared file changed, and the pages that changes;
- how each command was checked: by `--help` and the docs, or by running the page on a fresh
  development deployment.

Give the pull request's link back to whoever is releasing the fork.
