*[Hosted at NTUA](Hosted-at-NTUA) · [1. Prepare your code](Prepare-your-code) → **2. Your own chart** (route 2) → [3. Add the deploy pipeline](Add-the-deploy-pipeline) → [4. Deploy and check](Deploy-and-check)*

**Route 2.** You describe your containers with your own Helm chart. Choose
this if you already have a chart for your component. If you don't, use
[Your values file](Your-values-file) instead: it is less work and needs no
Kubernetes knowledge.

Your chart goes through the same deploy pipeline as everyone else's. Before
installing it, the pipeline checks it against the platform rules and refuses
it if one is broken.

---

## What to do

1. Put your chart in your repository, in `deploy/chart`.
2. Adapt it to the platform, using the table below.
3. Check it on your machine.

---

## Adapt your chart

| In your chart | Do this |
|---|---|
| **Names** | Every resource name starts with your Component ID: `xyz-inference-api`, not `inference-api`. |
| **Namespace** | Leave it out. The pipeline sets it. |
| **Images** | `<component id>/<name>:{{ .Values.dnavio.imageTag }}`. The pipeline builds the image and fills in the tag. |
| **Memory** | `resources.limits.memory` on every container, including init containers. |
| **Health checks** | A `readinessProbe` and a `livenessProbe` on every long-running container. |
| **Platform addresses** | `kafka:9092` and `http://keycloak:8080/realms/d-navio/protocol/openid-connect/token`. |
| **Your identity** | Read the client id and secret from the Secret `dnavio-component-credentials`, keys `<identity>-client-id` and `<identity>-client-secret`. |
| **Other credentials** | Always `valueFrom.secretKeyRef`, never a plain `value`. |
| **Services** | Type `ClusterIP` only. |
| **Remove** | Kafka, Redpanda, Keycloak and databases. Use the platform's broker and identity service; see the rules on [Hosted at NTUA](Hosted-at-NTUA#the-rules-on-both-routes). |

---

## Example

One container with an HTTP port. `deploy/chart/values.yaml`:

```yaml
dnavio:
  imageTag: dev          # the deploy pipeline replaces this with the commit id
```

`deploy/chart/templates/inference-api.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: xyz-inference-api                       # starts with your Component ID
spec:
  replicas: 1
  selector:
    matchLabels: { app: xyz-inference-api }
  template:
    metadata:
      labels: { app: xyz-inference-api }
    spec:
      containers:
        - name: inference-api
          # The tag comes from the pipeline.
          image: "xyz/inference-api:{{ .Values.dnavio.imageTag }}"
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
          env:
            - name: KAFKA_BOOTSTRAP
              value: kafka:9092
            - name: KAFKA_TOKEN_URL
              value: http://keycloak:8080/realms/d-navio/protocol/openid-connect/token
            - name: OUTPUT_TOPIC
              value: dnavio.xyz.faults.detected
            - name: KAFKA_CLIENT_ID             # your identity, from the platform's Secret
              valueFrom:
                secretKeyRef: { name: dnavio-component-credentials, key: svc-xyz-client-id }
            - name: KAFKA_CLIENT_SECRET
              valueFrom:
                secretKeyRef: { name: dnavio-component-credentials, key: svc-xyz-client-secret }
          resources:
            requests: { memory: 256Mi }
            limits: { memory: 256Mi }           # required on every container
          readinessProbe:
            httpGet: { path: /readyz, port: http }
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /healthz, port: http }
            initialDelaySeconds: 15
            periodSeconds: 20
---
apiVersion: v1
kind: Service
metadata:
  name: xyz-inference-api
spec:
  type: ClusterIP                               # the only type allowed
  selector: { app: xyz-inference-api }
  ports:
    - name: http
      port: 8080
      targetPort: http
```

**A background worker** has no port and no Service. Use the health command
from [Prepare your code](Prepare-your-code#background-workers-without-a-port)
for both probes:

```yaml
          readinessProbe:
            exec: { command: ["sh", "-c", "find /tmp/heartbeat -mmin -2 | grep -q ."] }
          livenessProbe:
            exec: { command: ["sh", "-c", "find /tmp/heartbeat -mmin -2 | grep -q ."] }
            initialDelaySeconds: 15
```

**Choosing memory:** measure it as described in
[Your values file](Your-values-file#choosing-memory). The total over all your
containers must stay within the memory allowance in the NTUA reply.

---

## Check it on your machine

This needs [Helm](https://helm.sh/docs/intro/install/) and Python with
`pyyaml`. Get the platform repository once, in the version given in the NTUA
reply:

```bash
git clone --branch <version> https://github.com/D-NAVIO-Project/d-navio-platform.git
```

Render your chart:

```bash
helm template xyz-infra deploy/chart > own.yaml
```

Check it against the platform rules:

```bash
python3 d-navio-platform/scripts/partner-policy/check_partner_chart.py xyz dnavio-dev own.yaml
```

**Expected:**

```
Checked 2 resources of xyz's chart: memory limits 256 Mi, storage requests 0.0 Gi
All platform rules satisfied.
```

If a rule is broken, each message names the resource and what to change, for
example:

```
::error::Deployment/inference-api: name must start with 'xyz-' so it cannot collide with other releases
::error::Deployment/xyz-inference-api container inference-api: resources.limits.memory is required
```

---

## What the deploy refuses

The pipeline runs the same check. Your chart is refused if it:

- creates anything not named `<component id>-...`, or sets another namespace;
- creates kinds other than Deployment, StatefulSet, Job, CronJob, Service,
  ConfigMap, Secret and PersistentVolumeClaim;
- has a Service that is not `ClusterIP`;
- has a container without a memory limit;
- uses host networking, host paths or privileged containers;
- runs a platform service (Kafka, Redpanda, Keycloak);
- puts a credential in a plain `value`.

Anything beyond this, such as permissions or storage that must survive
restarts, is arranged with the NTUA team first.

---

**Next:** [Add the deploy pipeline](Add-the-deploy-pipeline)
