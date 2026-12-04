# dapla-composer-build-scripts

Reusable GitHub Actions workflows and composite actions used to:

- Build and push container images for Dapla Composer sources.
- Validate and test Airflow DAGs.

It also provides a reusable workflow that statistics repositories call to
build images of their own code, plus an example Dockerfile (see
[Build image workflow](#build-image-workflow)).

## Statomaten workflow

[`statomaten.yaml`](.github/workflows/statomaten.yaml) is the single reusable
entry point for DAG checks and Composer Python image builds. It is triggered via
[`workflow_call`](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
and takes no inputs.

The `statomaten_inputs` job runs
[`tools/statomaten_inputs.py`](tools/statomaten_inputs.py), which compares the
event's base and head commits and decides what to run:

- **DAG checks** run on pull requests for each changed
  `automation/statomaten/<project>/dags` directory.
- **Image builds** run for each `automation/statomaten/<project>/pyproject.toml`
  that changed, on push events only. Pull requests do not publish
  images. Changes to other files (including lock files) do not trigger a build.

The caller controls which events invoke the workflow. Images are published on
every push the caller listens to, so limit `push` to trusted branches such as
`main`.

### Example usage

```yaml
on:
  pull_request:
  push:
    branches: [main]

jobs:
  statomaten:
    uses: statisticsnorway/dapla-composer-build-scripts/.github/workflows/statomaten.yaml@<release-tag>
    permissions:
      contents: read
      id-token: write
```

### Expected caller layout

```text
metadata/team-info.yaml                    # contains metadata.team_name (always required)
automation/statomaten/<project>/
  pyproject.toml                           # must set project.requires-python
  dags/                                    # Airflow DAGs and their tests
```

Each `<project>` folder is built as its own image. A `pyproject.toml` at the
repository root is ignored.

### Image configuration

For each changed project, the Python version is the highest supported version
satisfying `project.requires-python`, and selects the Buildpacks builder:

| Python | Builder |
|--------|---------|
| `3.11`–`3.13` | `gcr.io/buildpacks/builder:google-22` |
| `3.14` | `gcr.io/buildpacks/builder:latest` |

If no supported version satisfies `requires-python`, the workflow fails.

The `build_and_push` job authenticates with Workload Identity Federation using
service account `gh-actions-<team>@artifact-registry-5n.iam.gserviceaccount.com`,
builds from `automation/statomaten/<project>` using
[Cloud Native Buildpacks](https://buildpacks.io/), and pushes to
`europe-north1-docker.pkg.dev/artifact-registry-5n/<team>-docker/automation/airflow/<project>`
tagged with a build timestamp in Norwegian time (`Europe/Oslo`, `YYYY-MM-DD_HH-MM-SS`).

## Build image workflow

[`build-image.yaml`](.github/workflows/build-image.yaml) is a reusable
workflow that builds an image of a statistics repository and pushes it to
Artifact Registry, so its code can be run from Airflow with
`KubernetesPodOperator`. The workflow is maintained centrally here, so
statistics repositories only keep a small caller workflow and their own
`Dockerfile`.

### Usage

1. Add a `Dockerfile` to the statistics repository. You can start from
   [`example/Dockerfile`](example/Dockerfile).
2. Add a caller workflow, for example `.github/workflows/build-image.yaml` (see
   [`example/`](example/.github/workflows/build-image.yaml)):

```yaml
name: Build and Push Image

on:
  workflow_dispatch:

jobs:
  build:
    uses: statisticsnorway/dapla-composer-build-scripts/.github/workflows/build-image.yaml@<release-tag>
    permissions:
      contents: read
      id-token: write
    with:
      team_name: my-team
      dockerfile: Dockerfile
```

Then run **Build and Push Image** from the repository's Actions tab. Other
triggers, such as `push` to `main`, also work.

| Input        | Required | Description                                                              |
|--------------|----------|--------------------------------------------------------------------------|
| `team_name`  | yes      | Dapla team owning the Artifact Registry repository.                      |
| `dockerfile` | yes      | Path to the Dockerfile in the calling repository, relative to its root.  |

The image is built from the repository root as build context. The Python
version and everything else about the image are set in the caller's
`Dockerfile`.

The workflow outputs `image`, the fully qualified reference of the pushed image.

### Authentication

The workflow authenticates to Google Cloud with Workload Identity Federation;
no secrets are needed.

- The caller job must grant `id-token: write` (and `contents: read`), as in the
  example above. A reusable workflow cannot get more permissions than the caller
  gives it.
- The workflow impersonates
  `gh-actions-<team_name>@artifact-registry-5n.iam.gserviceaccount.com`. The
  GitHub identity token identifies the calling repository, so that repository
  must be allowed to use the team's service account through the `gh-actions`
  identity pool.

### Example Dockerfile

[`example/Dockerfile`](example/Dockerfile) is a starting point to copy and
adapt. Set the Python version with `ARG PYTHON_VERSION` (default `3.14`) in
line with `project.requires-python`. It uses `python:<PYTHON_VERSION>-slim`
and expects:

The image is pushed to
`europe-north1-docker.pkg.dev/artifact-registry-5n/<team>-docker/automation/airflow/<repository>`
tagged with a build timestamp in Norwegian time (`Europe/Oslo`, `YYYY-MM-DD_HH-MM-SS`).

## DAG checks

The `check-dags` job in [`statomaten.yaml`](.github/workflows/statomaten.yaml)
validates changed Airflow DAGs and runs their `pytest` tests on pull requests.

It checks each project under `automation/statomaten/*/dags` and uses the dependencies and validator in [`check-dags/`](check-dags/).

## Composite action: `wait-for-status`

[`.github/actions/wait-for-status`](.github/actions/wait-for-status/action.yaml)
polls the combined status checks on a pull request's head commit and waits for
the requested statuses to succeed, failing fast if any of them fail or if the
timeout is reached. It is useful for gating on external status reporters (for
example Atlantis plans).

| Input             | Default | Description                                                       |
|-------------------|---------|-------------------------------------------------------------------|
| `statuses`        | —       | Newline-delimited list of status contexts to wait for (required). |
| `timeout`         | `300`   | Seconds to poll before timing out.                                |
| `sleep_time`      | `5`     | Seconds to wait between polls.                                     |
| `initial_sleep`   | `10`    | Seconds to wait before the first poll.                            |
| `fail_on_destroy` | `true`  | Reserved for failing when a plan wants to destroy resources.      |

## Versioning

The currently published version is tracked in
[`version.yaml`](version.yaml). Callers should pin to a released tag containing
the workflow they use (`statomaten.yaml` or `build-image.yaml`) rather than a
moving branch.

## License

Distributed under the terms of the [MIT license][license],
_dapla-composer-build-scripts_ is free and open source software.

<!-- github-only -->

[license]: https://github.com/statisticsnorway/ssb-project-cli/blob/main/LICENSE
