*[Hosted at NTUA](Hosted-at-NTUA) · [1. Prepare your code](Prepare-your-code) → **2. Your values file** (route 1) → [3. Add the deploy pipeline](Add-the-deploy-pipeline) → [4. Deploy and check](Deploy-and-check)*

**Route 1.** The values file tells the platform which containers to run and
with which settings. It is one short file in your repository:
`deploy/dnavio-values.yaml`. You don't write any Kubernetes files; the
platform turns this file into running containers and applies the platform
rules for you.

Already have a Helm chart? See [Your own chart](Your-own-chart) instead.

---

## Start from this example

One entry per *internal container / pod* in your specification. This example
has two: a container with an HTTP port, and a background worker.

```yaml
partner: xyz                          # your Component ID, in lowercase
components:                           # one entry per container
  - name: inference-api               # runs as xyz-inference-api
    image: xyz/inference-api          # <component id>/<name>; no tag — the pipeline adds it
    port: 8080
    health: { readiness: /readyz, liveness: /healthz }
    memory: 256Mi
    env:                              # plain settings, visible in your repository
      KAFKA_BOOTSTRAP: kafka:9092
      KAFKA_TOKEN_URL: http://keycloak:8080/realms/d-navio/protocol/openid-connect/token
      OUTPUT_TOPIC: dnavio.xyz.faults.detected
      LOG_LEVEL: info
    secretEnv:                        # credentials, filled in by the platform
      KAFKA_CLIENT_ID: credentials/svc-xyz-client-id
      KAFKA_CLIENT_SECRET: credentials/svc-xyz-client-secret

  - name: detector                    # a background worker: no port
    image: xyz/detector
    healthCommand: ["sh", "-c", "find /tmp/heartbeat -mmin -2 | grep -q ."]
    memory: 128Mi
    env:
      KAFKA_BOOTSTRAP: kafka:9092
      KAFKA_TOKEN_URL: http://keycloak:8080/realms/d-navio/protocol/openid-connect/token
      INPUT_TOPIC: dnavio.dml.telemetry.normalized
      KAFKA_GROUP_ID: xyz-detector
      INFERENCE_URL: http://xyz-inference-api:8080   # calling your other container
    secretEnv:
      KAFKA_CLIENT_ID: credentials/svc-xyz-client-id
      KAFKA_CLIENT_SECRET: credentials/svc-xyz-client-secret
```

---

## How to fill it in

1. Set `partner` to your Component ID in lowercase.
2. Add one entry under `components` per container. Its `name` is the
   Container / Pod ID from your specification without the prefix:
   `xyz-inference-api` → `inference-api`.
3. For each container, set `image` (`<component id>/<name>`) and `memory`.
4. Containers with an HTTP port: set `port` and `health`.
   Background workers: leave out `port` and set `healthCommand`.
5. Under `env`, set every variable your code reads that is **not** a
   credential.
6. Under `secretEnv`, point your credential variables at the names in the
   NTUA reply: `credentials/<identity>-client-id` and
   `credentials/<identity>-client-secret`.

### All fields

| Field | What to put |
|---|---|
| `partner` | Your Component ID, lowercase. |
| `name` | The container name, lowercase with hyphens. It runs as `<component id>-<name>`; your other containers reach it at `http://<component id>-<name>:<port>`. |
| `image` | `<component id>/<name>`. Must match the image name in your deploy pipeline (next page). Never add a tag. |
| `port` | The port your container listens on. Leave out for background workers. |
| `health` | One path for both checks (`health: /healthz`), or `{readiness: ..., liveness: ...}`. |
| `healthCommand` | Background workers only: a command that succeeds when the worker is healthy, written as a list. |
| `memory` | How much memory the container gets. If it uses more, it is restarted. See *Choosing memory* below. |
| `env` | Settings that are not secret. The variable names are your own — whatever your code reads. |
| `secretEnv` | Credentials, written as `VARIABLE: credentials/<key>` for your identities. Third-party keys you listed in your access request are written as `VARIABLE: partner/<key>`; the NTUA reply gives you the key names. |
| `cpu` | Optional. `500m` is half a core, `1` is one core. |
| `replicas` | Optional, default 1. More than one only if your container can run as several copies. |
| `command`, `args` | Optional. Override the image's `ENTRYPOINT` / `CMD`. |

> **`env` or `secretEnv`?** Any variable with `PASSWORD`, `SECRET` or `TOKEN`
> in its name must be in `secretEnv`; the deploy refuses it in `env`.
> Addresses are not credentials: names ending in `_URL`, `_URI`, `_ENDPOINT`,
> `_PATH` or `_FILE` (such as `KAFKA_TOKEN_URL`) go in `env`.

---

## Choosing memory

1. Run the image on your machine
   ([Prepare your code, section 6](Prepare-your-code#6-test-the-image-on-your-machine))
   and give it realistic work: a burst of requests, or a batch of messages.
2. Read the highest `MEM USAGE` in `docker stats`.
3. Add about 50% and round up. Example: 140 MiB measured → `memory: 256Mi`.

| Language | Typical starting point |
|---|---|
| Go | `64Mi` |
| Python, Node.js | `128Mi` – `256Mi` |
| Java (JVM) | `512Mi` or more; also limit the heap, e.g. `-XX:MaxRAMPercentage=75` |

The total over all your containers must stay within the memory allowance in
the NTUA reply. If you need more, reply to your onboarding email thread.

---

## Check the file before pushing (optional)

This needs [Helm](https://helm.sh/docs/intro/install/). Get the platform
repository once, in the version given in the NTUA reply:

```bash
git clone --branch <version> https://github.com/D-NAVIO-Project/d-navio-platform.git
```

Then check your file:

```bash
helm template xyz d-navio-platform/helm/dnavio-component -f deploy/dnavio-values.yaml --set image.tag=test
```

**Expected:** a long list of the resources that will be created. If something
is wrong you get a message that names the container and the field to fix,
for example `components.detector: memory is required`.

The deploy is refused if the values file:

- runs a platform service or a database,
- misses `memory` or a health check on a container,
- adds a tag to an `image`,
- puts a credential in `env`.

**More examples:**
[full field reference](https://github.com/D-NAVIO-Project/d-navio-platform/blob/feat/test-producer/helm/dnavio-component/README.md) ·
[a six-container example (T4.2)](https://github.com/D-NAVIO-Project/d-navio-platform/blob/feat/test-producer/helm/dnavio-component/examples/t42-values.yaml)

---

**Next:** [Add the deploy pipeline](Add-the-deploy-pipeline)
