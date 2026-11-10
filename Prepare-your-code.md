*[Hosted at NTUA](Hosted-at-NTUA) · **1. Prepare your code** → 2. [Your values file](Your-values-file) or [Your own chart](Your-own-chart) → [3. Add the deploy pipeline](Add-the-deploy-pipeline) → [4. Deploy and check](Deploy-and-check)*

Six small changes make your code ready for the platform. At the end you have
an image that starts on your machine and answers a health check. This page is
the same for both routes.

| | Change |
|---|---|
| 1 | [Read settings from environment variables](#1-read-settings-from-environment-variables) |
| 2 | [Connect to Kafka with a token](#2-connect-to-kafka-with-a-token) |
| 3 | [Use the right topics](#3-use-the-right-topics) |
| 4 | [Add a health check](#4-add-a-health-check) |
| 5 | [Write a Dockerfile](#5-write-a-dockerfile) |
| 6 | [Test the image on your machine](#6-test-the-image-on-your-machine) |

---

## 1. Read settings from environment variables

Anything that differs between environments must come from an environment
variable, never from the code: addresses, client id, secret, topic names.
You choose the variable names. A typical set:

| Variable (your choice of name) | Value on the platform |
|---|---|
| `KAFKA_BOOTSTRAP` | `kafka:9092` |
| `KAFKA_TOKEN_URL` | `http://keycloak:8080/realms/d-navio/protocol/openid-connect/token` |
| `KAFKA_CLIENT_ID` | your identity's client id — filled in by the platform |
| `KAFKA_CLIENT_SECRET` | your identity's secret — filled in by the platform |
| `INPUT_TOPIC`, `OUTPUT_TOPIC` | e.g. `dnavio.dml.telemetry.normalized` |
| `KAFKA_GROUP_ID` | e.g. `xyz-detector` |

You set the values in the next step, in your values file (route 1) or your
own chart (route 2).

Stop with a clear message when a setting is missing, so a mistake shows up
at start-up and not later:

```python
import os

def setting(name):
    value = os.environ.get(name)
    if not value:
        raise SystemExit(f"missing required environment variable {name}")
    return value
```

---

## 2. Connect to Kafka with a token

Your Kafka client gets a token from Keycloak with its client id and secret,
and renews it before it expires. The Kafka library does the renewing; you
only supply a function that fetches a token.

### Python

`pip install confluent-kafka requests`

**Publishing:**

```python
import os, time, requests
from confluent_kafka import Producer

def fetch_token(_config):
    resp = requests.post(
        os.environ["KAFKA_TOKEN_URL"],
        data={"grant_type": "client_credentials",
              "client_id": os.environ["KAFKA_CLIENT_ID"],
              "client_secret": os.environ["KAFKA_CLIENT_SECRET"]},
        timeout=10,
    )
    resp.raise_for_status()
    token = resp.json()
    return token["access_token"], time.time() + token["expires_in"]

conf = {
    "bootstrap.servers": os.environ["KAFKA_BOOTSTRAP"],   # kafka:9092
    "security.protocol": "SASL_PLAINTEXT",
    "sasl.mechanism": "OAUTHBEARER",
    "oauth_cb": fetch_token,
}

def produce(topic, payload: bytes):
    result = {}
    p = Producer(conf)
    p.produce(topic, value=payload,
              on_delivery=lambda err, _msg: result.update(error=err))
    if p.flush(10) or result.get("error"):
        raise RuntimeError(f"delivery failed: {result.get('error')}")
```

> **Always check the delivery result**, as above. If Kafka refuses a message
> (for example on a topic your identity may not publish to), this is the only
> place it is reported.

**Reading** (same `conf` and `fetch_token`):

```python
from confluent_kafka import Consumer

consumer = Consumer({
    **conf,
    "group.id": os.environ["KAFKA_GROUP_ID"],   # e.g. xyz-detector
    "auto.offset.reset": "earliest",            # first start: read from the oldest kept message
})
consumer.subscribe([os.environ["INPUT_TOPIC"]])

while True:
    msg = consumer.poll(1.0)
    if msg is None:
        continue
    if msg.error():
        print("consumer error:", msg.error())
        continue
    handle(msg.value())          # your processing; msg.value() is bytes
```

### Go

<details>
<summary>Show the Go example (franz-go)</summary>

```go
import (
	"context"
	"os"

	"github.com/twmb/franz-go/pkg/kgo"
	"github.com/twmb/franz-go/pkg/sasl/oauth"
	"golang.org/x/oauth2/clientcredentials"
)

func newClient(ctx context.Context) (*kgo.Client, error) {
	// Caches the token and fetches a new one before it expires.
	tokens := (&clientcredentials.Config{
		ClientID:     os.Getenv("KAFKA_CLIENT_ID"),
		ClientSecret: os.Getenv("KAFKA_CLIENT_SECRET"),
		TokenURL:     os.Getenv("KAFKA_TOKEN_URL"),
	}).TokenSource(ctx)

	return kgo.NewClient(
		kgo.SeedBrokers(os.Getenv("KAFKA_BOOTSTRAP")), // kafka:9092
		kgo.SASL(oauth.Oauth(func(context.Context) (oauth.Auth, error) {
			t, err := tokens.Token()
			if err != nil {
				return oauth.Auth{}, err
			}
			return oauth.Auth{Token: t.AccessToken}, nil
		})),
		// For a reader, add:
		// kgo.ConsumerGroup(os.Getenv("KAFKA_GROUP_ID")),
		// kgo.ConsumeTopics(os.Getenv("INPUT_TOPIC")),
	)
}
```

</details>

### Java and other languages

Use the examples on [Hosted at your premises](Hosted-at-your-premises), with
the platform's internal values: `kafka:9092`, `SASL_PLAINTEXT`, no TLS and no
certificate.

---

## 3. Use the right topics

**Topics you read** — for each *Input* in your specification:

| Input type | Where it comes from |
|---|---|
| Live pilot data | `dnavio.dml.telemetry.normalized` (validated ship telemetry from T4.2) |
| Another component's output | That component's topic, as named in the NTUA reply |
| Historical pilot data | Not a topic — see *History* below |

**Topics you publish** — for each *Output* that goes through the message
broker, publish to the topic agreed in the NTUA reply.

Topics on the platform today:

| Topic | Published by | Contains | Kept for |
|---|---|---|---|
| `dnavio.dml.telemetry.normalized` | T4.2 (DML) | Validated live pilot data — **the one most components want** | up to 7 days |
| `dnavio.dml.telemetry.raw` | T4.2 (DML) | Live pilot data as received, before validation | up to 7 days |
| `dnavio.frs.failures.reported` | T4.2 (FRS) | Failure records | Indefinitely |
| `dnavio.frs.hydra.probability-update` | T4.2 (FRS) | Probability updates for HYDRA | 30 days |
| `dnavio.hydra.riskscores` | HYDRA | Risk scores *(nothing published yet)* | 7 days |
| `dnavio.frs.incidents.cyber` | Cybersecurity toolkit | Cyber incidents *(nothing published yet)* | Indefinitely |

**Message formats.** Write your code against the *Format & example* in the
producing component's specification, not against a sample message you
happened to receive. See
[What a message looks like](How-the-platform-works#what-a-message-looks-like).

**Group id.** Each reader needs a group id: your Component ID, then what the
reader does, e.g. `xyz-detector`. Kafka uses it to remember how far you have
read.

- Two readers with the **same** group id share the messages between them.
- Readers that must each see **every** message need **different** group ids.

**Where a new reader starts.** `auto.offset.reset: earliest` reads everything
still kept in the topic; `latest` reads only what arrives from now on. This
applies only the first time a group id is used. After that, Kafka continues
from where the group stopped.

**History.** Topics keep data for a limited time, so Kafka is not an archive.
Historical pilot data is held by T4.2. If you need it, mark the Input as
*Historical Pilot Data* in your specification and mention it in your access
request. Do not connect to another component's database.

**How your code starts work** — from the *Triggers* in your specification:

| Trigger type | In your code |
|---|---|
| Event / message, Data arrival | A reader loop on the topic (section 2) |
| API call | An HTTP endpoint; the container needs a port |
| Schedule | A timer inside a long-running container |
| User action | Your UI or API calls the code; see *Access from outside* on [Hosted at NTUA](Hosted-at-NTUA#what-the-platform-gives-you) |

---

## 4. Add a health check

The platform needs a way to ask each container "are you working?". It uses
the answer to know when your container is ready, and to restart it if it
hangs.

### Containers with an HTTP port

Add a path that returns 200 when the container works. In FastAPI:

```python
@app.get("/healthz")
def healthz():
    return {"status": "ok"}
```

If you can, also add a *readiness* path (e.g. `/readyz`) that returns 200
only once the container has connected to what it needs, such as Kafka.

| Check | When | What happens |
|---|---|---|
| **Readiness** | Every 10 seconds | Until it returns 200, the container gets no traffic and the deploy waits (up to 5 minutes) |
| **Liveness** | Every 20 seconds, starting 15 seconds after start-up | After 3 failures in a row, the container is restarted |

Keep the liveness path fast (it must answer within 5 seconds) and independent
of other components. If it failed whenever Kafka is briefly unreachable, your
container would be restarted for no reason.

### Background workers without a port

Give a command that succeeds when the worker is healthy. A simple pattern:
the worker touches a file on every loop, and the command checks that the file
is recent.

```python
import pathlib
heartbeat = pathlib.Path("/tmp/heartbeat")

while True:
    ...                  # one round of work, e.g. consumer.poll(...)
    heartbeat.touch()
```

The command that checks it, which you use in the next step:

```bash
sh -c "find /tmp/heartbeat -mmin -2 | grep -q ."   # succeeds if touched in the last 2 minutes
```

---

## 5. Write a Dockerfile

The platform runs Kubernetes. A Dockerfile is still how you describe your
image: the pipeline builds the image from it, and Kubernetes runs it.

One image per container. A typical Python container:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8080
# Listen on 0.0.0.0, not 127.0.0.1 — otherwise the health checks cannot reach it.
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
```

- **Several containers from one code base?** One Dockerfile can build all of
  them with a build argument: `ARG SERVICE`, then e.g.
  `CMD python -m "services.${SERVICE}"`. The pipeline passes the argument.
- **No registry needed.** The pipeline builds each image from your repository
  on the platform, names it `<component id>/<container>` (e.g.
  `xyz/inference-api`) and tags it with the commit it was built from. You
  don't publish images or choose version tags.
- **Don't bundle platform services.** No Kafka, Redpanda or Keycloak of your
  own. Remove them from any Docker Compose file you deploy from, and point
  your code at the platform's addresses.

A complete working example is the platform's own test component:
[apps/test-producer](https://github.com/D-NAVIO-Project/d-navio-platform/tree/feat/test-producer/apps/test-producer).

---

## 6. Test the image on your machine

Build it:

```bash
docker build -t xyz/inference-api .
```

Run it with placeholder settings:

```bash
docker run --rm -p 8080:8080 -e KAFKA_BOOTSTRAP=localhost:9092 -e KAFKA_TOKEN_URL=http://localhost/token -e KAFKA_CLIENT_ID=test -e KAFKA_CLIENT_SECRET=test xyz/inference-api
```

In a second terminal, ask the health check:

```bash
curl -i http://localhost:8080/healthz
```

**Expected:** `HTTP/1.1 200 OK`.

The platform's Kafka is not reachable from your machine, so connection errors
in the log are normal here. You are checking that the image starts, listens
on its port and answers the health path.

While it runs, note its memory use. You need the number in the next step:

```bash
docker stats --no-stream
```

---

**Next:** describe your containers, on the route you chose on
[Hosted at NTUA](Hosted-at-NTUA#choose-your-route):

- **Route 1** → [Your values file](Your-values-file)
- **Route 2** → [Your own chart](Your-own-chart)
