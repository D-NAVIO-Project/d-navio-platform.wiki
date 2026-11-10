*Step 3 of 4 · [Home](Home) → [How the platform works](How-the-platform-works) → [Request access](Request-access) → **Hosted at NTUA***

Your containers run on the D-NAVIO platform at NTUA. You add a few files to
your repository and push; the platform builds your containers and starts
them.

**Before you start**, have these ready:

- [ ] The NTUA reply to your [access request](Request-access) (identities, topics, memory allowance, pipeline version)
- [ ] Your code in a repository in the `D-NAVIO-Project` GitHub organisation
- [ ] [Docker](https://docs.docker.com/get-docker/) on your machine, to test your images

---

## Choose your route

There are two ways to tell the platform how to run your containers. Both use
the same build and deploy pipeline and follow the same rules.

| | **Route 1 — Settings file** | **Route 2 — Your own chart** |
|---|---|---|
| Choose it if | You have no Helm chart, or you want the least work | You already have a Helm chart for your component |
| You write | One short file that lists your containers | Helm templates for your containers |
| Kubernetes knowledge needed | None | Helm and Kubernetes basics |
| The platform rules | Applied for you | You apply them; the deploy checks your chart before installing it |
| Page | [Your values file](Your-values-file) | [Your own chart](Your-own-chart) |

**Not sure?** Use route 1.

---

## The four steps

| | Step | You do | You end up with |
|---|---|---|---|
| 1 | [Prepare your code](Prepare-your-code) | Read settings from the environment, connect to Kafka, add a health check and a Dockerfile | An image that starts and answers a health check |
| 2 | Describe your containers | **Route 1:** [Your values file](Your-values-file) · **Route 2:** [Your own chart](Your-own-chart) | A description the platform can run |
| 3 | [Add the deploy pipeline](Add-the-deploy-pipeline) | Add one GitHub Actions file | Automatic build and deploy on every push |
| 4 | [Deploy and check](Deploy-and-check) | Push, then read the result | Running containers, a test message received |

At the end, your repository contains:

```
your-repository/
├── Dockerfile                    # step 1 — how to build your container's image
├── ...                           #          your code
├── deploy/
│   ├── dnavio-values.yaml        # step 2, route 1 — your settings file
│   └── chart/                    # step 2, route 2 — your own chart
└── .github/workflows/
    └── dnavio-deploy.yml         # step 3 — the deploy pipeline
```

---

## What the platform gives you

Your code connects to these. The addresses are the same for every component
hosted at NTUA.

| | |
|---|---|
| **Message broker (Kafka)** | `kafka:9092` — security protocol `SASL_PLAINTEXT`, mechanism `OAUTHBEARER` |
| **Token address (Keycloak)** | `http://keycloak:8080/realms/d-navio/protocol/openid-connect/token` |
| **Your identities** | A client id and a secret per identity, handed to your containers by the platform. You never see the secret. |
| **Your other containers** | `http://<component id>-<name>:<port>`, e.g. `http://xyz-inference-api:8080` |
| **Access from outside** | Not by default: containers are reachable only inside the platform. If one has its own UI or an API used from outside, say so in your specification and the NTUA team arranges it. |

Inside the platform you need no TLS certificate: traffic stays on the
platform's internal network.

---

## The rules, on both routes

All components share one platform, so every component follows these.

| Rule | Why |
|---|---|
| Every name starts with your Component ID (`xyz-...`) | Components cannot collide with each other |
| Every container has a memory limit | One component cannot take the memory the others need |
| Every container has a health check | The platform knows when a container is ready, and restarts it if it hangs |
| Credentials come from the platform, never from a file in your repository | Secrets stay out of GitHub |
| No Kafka, Redpanda or Keycloak of your own | There is one broker and one identity service |
| No databases | On the platform, only the Data Management Layer (T4.2) runs databases. If your component must keep data, say so in your access request. |
| Containers are reachable only inside the platform | Access from outside is arranged with the NTUA team |

---

## Checklist

Tick these off as you go through the pages.

- [ ] Settings read from environment variables
- [ ] Kafka client uses OAUTHBEARER and checks delivery errors
- [ ] Health check in every container
- [ ] Image builds and answers its health check on your machine
- [ ] Your containers described: values file (route 1) or your own chart (route 2)
- [ ] Deploy pipeline added; image names match your values file or chart
- [ ] First pipeline run is green
- [ ] Test message published and received

---

**Next:** [Prepare your code](Prepare-your-code)
