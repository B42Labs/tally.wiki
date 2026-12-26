<!-- planwerk-agent: captured from b42labs/tally#105 -->

# A job that runs npm ci holds no write scope

**Summary**: Never give a write scope to a CI job that runs `npm ci` or the site build; run each step that needs one in a job of its own that installs no npm packages.

`npm ci` and the VitePress build run the install and build scripts of the whole npm dependency tree. A postinstall script can overwrite an action that the same job invokes later and take the token that step receives. Running the privileged step after the build, in the same job, therefore does not protect the token.

`.github/workflows/deploy-docs.yaml` has three jobs for this reason:

- `configure` holds `pages: write` and runs `actions/configure-pages` as its only step.
- `build` holds `contents: read`, checks out with `persist-credentials: false` and runs npm.
- `deploy` holds `pages: write` and `id-token: write` and runs `actions/deploy-pages`.

The `docs` job of `.github/workflows/ci.yaml` runs the same build under the workflow's `contents: read`.

The split works because `base: '/tally/'` is written into `docs/.vitepress/config.mts`, so `build` needs no output of `configure-pages`. If the build ever needs one, pass it between the jobs as a job output.
