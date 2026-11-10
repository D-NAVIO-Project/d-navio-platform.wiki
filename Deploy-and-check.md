*[Hosted at NTUA](Hosted-at-NTUA) · [1. Prepare your code](Prepare-your-code) → 2. [Your values file](Your-values-file) or [Your own chart](Your-own-chart) → [3. Add the deploy pipeline](Add-the-deploy-pipeline) → **4. Deploy and check***

Everything is in your repository now. Pushing starts the pipeline; this page
shows how to read the result and confirm that your component works.

---

## 1. Push

Commit the files from the previous pages and push to `main`:

- your `Dockerfile` and code changes
- `deploy/dnavio-values.yaml` (route 1) or `deploy/chart/` (route 2)
- `.github/workflows/dnavio-deploy.yml`

## 2. Watch the run

In your repository on GitHub, open **Actions → Deploy to D-NAVIO** and click
the newest run. It shows one **build** job per container, then **deploy**.

A run takes a few minutes. Builds run one at a time on a shared machine, so
your run may first wait for another component's build.

## 3. Read the result

### Green run

- The run's summary page lists your containers as `Running`.
- Open the **deploy** job and expand **Pod logs** to see each container's
  start-up. Check that it connected to Kafka without errors.

### Red run

Open the job with the red mark, then the step that failed.

| What you see | What it means |
|---|---|
| Route 1: a message naming a field, e.g. `components.detector: memory is required` | The values file breaks a rule. Fix the field it names. |
| Route 2: a message naming a resource, e.g. `Deployment/xyz-detector container detector: resources.limits.memory is required` | Your chart breaks a rule. Fix the resource it names; see [Your own chart](Your-own-chart#what-the-deploy-refuses). |
| A container that did not start | Expand the **Diagnostics** groups. The events say why it was not started or not ready; the logs show crashes, including from before the last restart. |
| Anything else | See [Troubleshooting](Troubleshooting). |

## 4. Check end to end

A green run means your containers started. To confirm the integration works:

1. Publish one test message to a topic you own.
2. Confirm that your reader, or the component that reads it, receives it.

Only then is the integration done. Tell the NTUA team by replying to your
onboarding email thread.

---

## Afterwards

| To... | Do this |
|---|---|
| Deploy a change | Push to `main`. Every push rebuilds and redeploys. |
| Run again without a change | **Actions → Deploy to D-NAVIO → Run workflow**, or **Re-run jobs** on an existing run. |
| Undo a bad change | `git revert <commit>` and push. The previous version is rebuilt and deployed. |
| Remove a container | Delete it from your values file or chart, and from `matrix.container`, then push. Update your specification too. |
| Change memory, topics or identities | Reply to your onboarding email thread first. |
| Deploy to `pilot` | Only once agreed with the NTUA team. They tell you when and how. |

---

**Done?** Go back to the [checklist](Hosted-at-NTUA#checklist) and make sure
every box is ticked.

**Stuck?** See [Troubleshooting](Troubleshooting), or email
[wp4@d-navio.eu](mailto:wp4@d-navio.eu) with a link to the failed run.
