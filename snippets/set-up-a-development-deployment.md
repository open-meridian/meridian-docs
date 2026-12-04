!!! info "For the agent"
    - Work through the steps in order. Before each, run its check: if it passes, the step is done,
      so skip it. Every step is safe to run again.
    - At a step marked **You**, stop. Tell the person what to do and why only they can, wait until
      they say it is done, then run its check.
    - Never type, read or ask for a password, a code or a key, and never take a step that spends
      money.
    - Pass `--yes` to `meridian plugin launch` only after the person has approved the roles you
      showed them.
    - A command that exits 3 needs the person to run `meridian connect`.

## What you need

- macOS or Linux, with Docker and git.
- A Kubernetes cluster on this machine with an ingress controller, such as Rancher Desktop, Docker
  Desktop or k3s, with `kubectl` pointing at it, and `helm` 3.14 or newer.
- An account on <https://open-meridian.com>. Signing up is free.

## 1. Check this machine

**Agent.**

```bash
meridian --version
```

If `meridian` is not found, install it. It goes in `~/.local/bin` and needs no `sudo`:

```bash
curl -fsSL https://open-meridian.com/install | sh
```

Then check Docker, the cluster and everything an install needs:

```bash
docker version --format '{{.Server.Version}}'
kubectl config current-context
meridian doctor
```

**Check:** `meridian --version` says 0.1.61 or later, Docker prints a version, and `meridian doctor`
ends `doctor: nothing here would stop an install`. For each line it marks `stops`, do what it says
and run it again. If there is no cluster at all, hand over to the person: installing one is
theirs.

## 2. Register the deployment

**You.** Only you can make an account on the platform and take a code it issues.

1. Sign in at <https://open-meridian.com>, or sign up, and open a project where you are an Owner or
   Admin.
2. Open **Deployments**, choose **Register deployment**, name it, and choose **Register**.
3. Copy its identifier, which starts `DEP-`, and give it to your agent.
4. On the deployment's menu, choose **Issue enrolment code**. It is shown once and lasts a day.
   Keep it to yourself: it is a credential, and you use it in the next step.

**Agent:** stop here and ask the person for the `DEP-` identifier. Never ask for the code.

## 3. Install the deployment

**You.** Run this in your own terminal: it reads the enrolment code from your environment, and it
may ask you to trust this machine's certificate authority, which on macOS asks for your password.

```bash
export MERIDIAN_ENROLMENT_CODE=ENR-XXXX-XXXX-XXXX
meridian up --id DEP-XXXXXXXXXXXXXXXXXXXXXXXXXX --development --no-archive --chart-version 0.1.632
```

`--development` lets plugins run code as it is written, which nobody has reviewed. Never use it on
a deployment your firm depends on. See [Development deployments](../../concepts/development-deployments.md).

**Agent:** before the person runs it, check whether it is done already:

```bash
meridian status
```

**Check:** `broker`, `conductor`, `dashboard` and `first-run` are 1/1 and `key` is Completed. Until
the next step, `street`, `instrument` and `migrate` stay in `CreateContainerConfigError`; that is
expected.

## 4. Answer the first-run wizard

**You.** The wizard makes your account and sets your password, and its code comes from the
platform.

1. On the platform, check the deployment shows **Connected**, then choose **Issue first-run code**
   on its menu.
2. Open <https://meridian.localhost/first-run>. Check that the fingerprint it shows matches the
   platform's, enter the code, and choose **Continue**.
3. **Database:** *Start one inside this cluster*.
4. **Signing in:** *We have no directory: make me an account*, with a password of at least 12
   characters.
5. **Address:** `https://meridian.localhost`.
6. **Review and apply:** choose **Test**, fix what it names, then **Apply**.

**Check (agent):** a couple of minutes after **Apply**, `meridian status` shows every component
ready.

## 5. Sign the CLI in

**You.** It signs in through your browser, so an agent cannot.

```bash
meridian connect
```

Sign in, then choose **Allow** to let the CLI on this computer act as you. Every command your agent
runs after this acts on that delegation, recorded as yours.

**Check (agent):**

```bash
meridian plugin list
```

It exits 0. Exit 3 means not connected: ask the person to run `meridian connect` again.

## 6. Connect your agent to the deployment

**You.** Signing in and consenting are yours.

1. In your agent, add the deployment's MCP surface as a connector, at
   `https://meridian.localhost/mcp`. If your agent has to restart to load it, start it again with
   this page's address: every step already done passes its check.
2. Sign in when it asks. On **Allow a client to act as you**, choose **everything you hold, as that
   changes**, or tick **Deployment admin** and each plugin this page launches.

**Check (agent):** the deployment's tools are listed to you, and `dashboard__list_plugins` answers.
If your agent cannot use an MCP connector, each later step that names a tool says what the person
does instead, on the dashboard at <https://meridian.localhost>.

## 7. Bring in the ECB's reference rates

**Agent,** with the person's yes to the plugin's role. plugin-ecb records the European Central
Bank's euro reference rates. It needs no key and no account.

```bash
[ -d plugin-ecb ] || git clone --quiet --depth 1 --branch v0.6.1 https://github.com/open-meridian/plugin-ecb.git
meridian plugin list
```

Unless `Versions:` lists `ecb 0.6.1`, upload it. It builds the image with Docker:

```bash
meridian plugin upload --dir plugin-ecb
```

Unless `Launches:` lists `ecb  ecb 0.6.1  launched`, tell the person it asks for one role, `data`,
which records a vendor's data in the deployment, and wait for their yes. Then:

```bash
meridian plugin launch ecb 0.6.1 --instance ecb --yes
```

**Check:** `meridian plugin list` lists `ecb  ecb 0.6.1  launched`.
