*[Home](Home) → **Troubleshooting***

Find the message you see, then follow the fix. If nothing matches, see
[Ask for help](#ask-for-help) at the bottom.

| Where it goes wrong | Section |
|---|---|
| The pipeline run is red before anything starts | [The pipeline refuses to build or deploy](#the-pipeline-refuses-to-build-or-deploy) |
| The pipeline deployed, but a container does not run | [A container does not start](#a-container-does-not-start) |
| Your code cannot log in or use a topic | [Kafka and Keycloak](#kafka-and-keycloak) |
| You connect from your own premises | [Connecting from your premises](#connecting-from-your-premises) |
| Everything runs, but data is missing | [Messages do not arrive](#messages-do-not-arrive) |

---

## The pipeline refuses to build or deploy

*Hosted at NTUA.* Open the red job in **Actions**, then the step that failed.

| You see | It means | Fix |
|---|---|---|
| `workflow was not found` | The version after `@` is wrong | Use the pipeline version from the NTUA reply, in all three places ([Add the deploy pipeline](Add-the-deploy-pipeline#what-to-change)) |
| The run waits a long time before **build** starts | Another component is building | Wait. Builds run one at a time on a shared machine. |
| Build fails at `COPY` | A path in the Dockerfile is outside the build folder | Set `context` to the folder the `COPY` paths start from |
| `partner '...' must be lowercase letters, digits and hyphens` | The Component ID has capitals or other characters | Write it in lowercase, e.g. `xyz` |
| `values file '...' not found in the repository` / `no Chart.yaml in '...'` | The path in the `deploy` job is wrong | Check `values:` or `chart:` against the real path in your repository |
| `image xyz/... has not been built` | The image name in your values file or chart differs from the one the pipeline built | Make them match: `matrix.container` in the pipeline, and `image` in the values file or chart |
| `components.<name>: ...` | **Route 1.** The values file breaks a rule | Do what the message says, e.g. add `memory`, add `health`, move a variable to `secretEnv` |
| `components.<name>: secretEnv ... has no key "..."` | **Route 1.** The identity name is misspelled, or the identity is not set up yet | Compare with the NTUA reply. If it matches, email the NTUA team. |
| `<Kind>/<name>: ...`, e.g. `Deployment/inference-api: name must start with 'xyz-'` | **Route 2.** Your chart breaks a rule | Fix the resource it names; see [what the deploy refuses](Your-own-chart#what-the-deploy-refuses) |
| `the platform is not deployed in dnavio-...` | The platform itself is down or being updated | Email the NTUA team |

---

## A container does not start

*Hosted at NTUA.* In the failed **deploy** job, expand the **Diagnostics**
groups: they show each container's events and logs.

| You see | It means | Fix |
|---|---|---|
| `CreateContainerConfigError` | The container asks for a credential that does not exist | Check the identity names in your values file or chart against the NTUA reply |
| `ImagePullBackOff` or `ErrImagePull` | The platform cannot find the image | Check the image name. On route 2, check that the tag is `{{ .Values.dnavio.imageTag }}`. |
| `OOMKilled` | The container used more memory than its limit | Raise `memory`, within your allowance. If you need more, reply to your onboarding email thread. |
| `CrashLoopBackOff` | Your program starts and stops again | Read the logs under **Diagnostics**, including the logs from before the last restart. Often a missing setting. |
| Not ready; the deploy waits and then fails | The health check does not succeed | Check the port and the health path, and that your program listens on `0.0.0.0`, not `127.0.0.1` |
| The container restarts every few minutes | The liveness check fails from time to time | Keep the health path fast and independent of Kafka; see [Add a health check](Prepare-your-code#4-add-a-health-check) |
| `missing required environment variable ...` in the logs | A setting your code reads is not set | Add it to `env` or `secretEnv` in your values file, or to your chart |

---

## Kafka and Keycloak

*Both paths.*

| You see | It means | Fix |
|---|---|---|
| `invalid_client` or `401` from Keycloak | Wrong client id or secret | **At NTUA:** check the identity names against the NTUA reply. **At your premises:** check for copy mistakes, and that you use the set for the right environment. |
| `SASL authentication failed`, or the token is refused | The token comes from the wrong address, or is not sent at all | Use exactly the token address given to you, and check `sasl.mechanism` is `OAUTHBEARER` |
| `TOPIC_AUTHORIZATION_FAILED` | Your identity may not publish to that topic | Check the topic name. If it is right, reply to your onboarding email thread. |
| `UNKNOWN_TOPIC_OR_PARTITION` | The topic does not exist | Check the spelling against the NTUA reply. Topics are created by the NTUA team, not by your code. |
| Publishing seems to work, but nothing arrives | The delivery failed and your code did not check | Check the delivery result on every publish; see [the Python example](Prepare-your-code#2-connect-to-kafka-with-a-token) |
| `Leader not available`, or the connection drops for a short time | The broker is restarting | Let the client retry; it reconnects on its own. If it lasts more than a few minutes, email the NTUA team. |
| Message larger than allowed (`MSG_SIZE_TOO_LARGE`) | The message is over 1 MB | Send a reference to the data instead of the data itself |

---

## Connecting from your premises

| You see | It means | Fix |
|---|---|---|
| The connection times out | Your network blocks outgoing connections | Run the checks in [Check your network](Hosted-at-your-premises#2-check-your-network); ask your network team to allow both addresses |
| `Connection refused` | Wrong address or port | Compare with the addresses the NTUA team sent you |
| `certificate verify failed` or `SSL handshake failed`, from the **broker** | `ca.crt` is missing, or is the one from the other environment | Point your client at the right `ca.crt`. Never switch verification off. |
| The same, from **Keycloak** (`PKIX path building failed` in Java) | **On dev:** your client uses `ca.crt`, but Keycloak has a public certificate there. **On pilot:** your client does not use `ca.crt` for the token address | Follow [`ca.crt` and Keycloak](Hosted-at-your-premises#1-receive-and-store-your-credentials) |
| It works on dev but not on pilot | Each environment has its own secret, certificate and addresses | Use the pilot set |

---

## Messages do not arrive

| You see | It means | Fix |
|---|---|---|
| Your reader receives nothing | The topic is empty, or your group id already read everything | Publish a test message. To read from the start again, use a new group id. |
| A new reader misses older messages | It started with `auto.offset.reset: latest` | Use `earliest` the first time a group id is used |
| Two readers each get only part of the messages | They share one group id | Give each reader that must see everything its own group id |
| Older data is gone | Topics keep messages for a limited time | Read sooner, or ask for history; see [Use the right topics](Prepare-your-code#3-use-the-right-topics) |
| The same message arrives twice | Normal after a restart or a retry | Make your processing safe to repeat |

---

## Ask for help

Email [wp4@d-navio.eu](mailto:wp4@d-navio.eu), or reply to your onboarding
email thread, with:

- your Component ID and the environment (dev or pilot),
- a link to the failed pipeline run, or the exact error text,
- when it happened.

**Never send a secret or a token**, not even to show what you used.
