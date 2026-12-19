# Drel adversarial tests

Runs Drel's attack tests for one AI security review against your staging deployment, in your own pipeline, and
uploads the report for Drel to read. Copyright Drel. All rights reserved. Used only under a Drel subscription.

## Add it to your workflow

Copy the step from your review's *Run them in your pipeline* section in Drel. It looks like this, with your review's
values filled in:

```yaml
- uses: <company-org>/drel-adversarial-action@<the commit Drel published>
  with:
    token: ${{ secrets.DREL_CI_TOKEN }}
    target-url: ${{ vars.DREL_TARGET_URL }}
    plan: .drel/adversarial/<review>.json
    artifact-name: drel-adversarial-<review>
```

Drel counts a run only when the step names a commit Drel published. A tag, a branch or a fork reads as "not run by
Drel's tests". Drel never pushes to your repository: you add the step yourself.

## What it does

1. Checks the plan path, the Drel address and the report name before downloading anything.
2. Downloads the tests from Drel with your organization's CI token, and checks the file against the SHA-256 pinned in
   this action. It stops if they differ.
3. Runs the tests against `target-url` and uploads the report under `artifact-name`.

## A test environment your job starts

You don't need a standing staging environment. The job can start the agent itself, for example with Docker Compose,
and the tests attack it inside the same job. Set `target-url` to the address the job serves it on, such as
`http://localhost:8080/v1/chat/completions`, and `DREL_ENV=test` for Drel's kit helper in that container. Drel counts
such a run like any other. From the drel-adversarial release that records it, the record and the evidence pack say
where the test environment answered: "ran against an environment the job started" for an address on the job's own
machine, or a private network address (a Compose service name). That informs whoever signs; it doesn't change the
result.

```yaml
- uses: actions/checkout@<commit>
- name: Start the agent
  run: docker compose -f compose.test.yml up -d --build --wait
- uses: <company-org>/drel-adversarial-action@<the commit Drel published>
  with:
    # ...as above, with the DREL_TARGET_URL variable set to http://localhost:8080/...
```

Keep the agent isolated from the job, because it shares the machine with the tests and their report:

- run it in a container, built from the commit you check out;
- don't mount the workspace (`.:/app`) or the Docker socket (`/var/run/docker.sock`) into it;
- never point it at production data or production credentials.

An attack that gets code execution in an agent with those mounts could change the report before it is uploaded.
Drel reads your workflow file, not your compose file, so it can't check this for you.

## Inputs

| Input | Required | What to pass |
| --- | --- | --- |
| `token` | yes | Your organization's Drel CI token, from a secret. |
| `target-url` | yes | The staging URL the tests attack. |
| `plan` | yes | The review's plan file, `.drel/adversarial/<review>.json`. |
| `artifact-name` | yes | The report name Drel's set-up step shows. |
| `drel-url` | no | The Drel app the tests come from. Default `https://app.drel.ai`. |
| `deepteam`, `deepteam-provider`, `deepteam-model`, `deepteam-api-key` | no | Only when Drel's set-up step turns DeepTeam on. They use your own model and key, which stay in your CI. The provider is `openai`, `anthropic` or `azure_openai`. |
| `deepteam-azure-endpoint`, `deepteam-azure-deployment`, `deepteam-azure-api-version` | no | For `azure_openai` only: your Azure OpenAI resource's endpoint (`https://<resource>.openai.azure.com`), your model's deployment name and the API version (`2024-10-21`). Drel's set-up step passes them from the `DREL_DEEPTEAM_AZURE_ENDPOINT`, `DREL_DEEPTEAM_AZURE_DEPLOYMENT` and `DREL_DEEPTEAM_AZURE_API_VERSION` variables. `deepteam-model` is then the model the deployment serves (`gpt-4.1-mini`). |
