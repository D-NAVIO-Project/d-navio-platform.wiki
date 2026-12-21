*Step 3 of 4 · [Home](Home) → [How the platform works](How-the-platform-works) → [Request access](Request-access) → **Hosted at your premises***

Your component runs in your own environment and connects to the D-NAVIO
platform over the internet. You deploy and operate it yourself; the platform
gives you an identity and access to the message broker.

This page writes the platform's addresses as placeholders: `<broker>` for the
broker address and `<keycloak>` for the Keycloak address. The NTUA team sends
you the real values.

**Before you start:** your [access request](Request-access) is approved.

---

## The six steps

| | Step | You end up with |
|---|---|---|
| 1 | [Receive and store your credentials](#1-receive-and-store-your-credentials) | Client id, secret, certificate and addresses, kept safely |
| 2 | [Check your network](#2-check-your-network) | Both platform addresses reachable from your server |
| 3 | [Get a token by hand](#3-get-a-token-by-hand) | Proof that your credentials work |
| 4 | [Configure your Kafka client](#4-configure-your-kafka-client) | Code that connects with a token over TLS |
| 5 | [Use the right topics](#5-use-the-right-topics) | The topic names and group ids in your settings |
| 6 | [Test end to end](#6-test-end-to-end) | A test message published and received |

---

## 1. Receive and store your credentials

After approval, the NTUA team sends you these through a private channel
agreed with you, never in the onboarding email thread:

| Item | What it is |
|---|---|
| **Client id** | The name of your identity, e.g. `svc-xyz` |
| **Client secret** | The secret that goes with it |
| **`ca.crt`** | The D-NAVIO certificate. Your client uses it to check that it is really talking to the platform: always for the broker, and on **pilot** also for Keycloak. |
| **`<broker>`** | The broker address, as `host:port` |
| **`<keycloak>`** | The Keycloak address, starting with `https://` |

Keep the client secret where your environment keeps secrets: a vault, a
Kubernetes Secret, or a protected environment variable on the server. Never
put it in your repository or your code, and never share it with another team.

The **dev** and **pilot** environments each have their own set. A secret or
certificate from dev does not work on pilot.

> **`ca.crt` and Keycloak.** On **dev**, Keycloak has a public certificate that
> every system already trusts, so don't use `ca.crt` for it. On **pilot**, use
> `ca.crt` for Keycloak too. The broker needs `ca.crt` on both.

---

## 2. Check your network

Run these from the machine your component will run on.

The broker:

```bash
nc -zv <broker host> <broker port>
```

**Expected:** `succeeded` or `open`.

Keycloak:

```bash
curl -s -o /dev/null -w "%{http_code}\n" <keycloak>/realms/d-navio/.well-known/openid-configuration
```

**Expected:** `200`. On **pilot**, add `--cacert ca.crt` right after `curl`.

If either one times out, ask your network team to allow outgoing connections
to both addresses. If they are allowed and it still fails, email the NTUA
team.

---

## 3. Get a token by hand

This confirms your client id and secret before you write any code:

```bash
curl -s -X POST <keycloak>/realms/d-navio/protocol/openid-connect/token -d grant_type=client_credentials -d client_id=<your client id> -d client_secret=<your client secret>
```

On **pilot**, add `--cacert ca.crt` right after `curl`.

**Expected:** a JSON answer that contains an `access_token`:

```json
{ "access_token": "eyJhbGciOi...", "expires_in": 300, "token_type": "Bearer" }
```

| You get | It means |
|---|---|
| `invalid_client` or `401` | The client id or secret is wrong. Check for copy mistakes, and that you use the set for the right environment. |
| Nothing at all, or a certificate error | **On dev:** leave out `--cacert`. **On pilot:** `ca.crt` is missing or is the one from dev. Replace `-s` with `-sS` to see the error. |

---

## 4. Configure your Kafka client

| Setting | Value |
|---|---|
| Bootstrap server | `<broker>` |
| Security protocol | `SASL_SSL` |
| SASL mechanism | `OAUTHBEARER` |
| Token address | `<keycloak>/realms/d-navio/protocol/openid-connect/token` |
| Trusted certificate, broker | `ca.crt` |
| Trusted certificate, token address | dev: none needed · pilot: `ca.crt` |

Your client fetches a token with its client id and secret and renews it
before it expires (every 5 minutes). The Kafka library does the renewing.

Read all of these from environment variables, not from the code.

### Python

`pip install confluent-kafka requests`

```python
import os, time, requests
from confluent_kafka import Producer, Consumer

CA_FILE = os.environ["KAFKA_CA_FILE"]                     # path to ca.crt, for the broker
TOKEN_CA = os.environ.get("KEYCLOAK_CA_FILE", True)       # pilot: path to ca.crt; dev: don't set it

def fetch_token(_config):
    resp = requests.post(
        os.environ["KAFKA_TOKEN_URL"],                    # <keycloak>/realms/d-navio/protocol/openid-connect/token
        data={"grant_type": "client_credentials",
              "client_id": os.environ["KAFKA_CLIENT_ID"],
              "client_secret": os.environ["KAFKA_CLIENT_SECRET"]},
        timeout=10,
        verify=TOKEN_CA,
    )
    resp.raise_for_status()
    token = resp.json()
    return token["access_token"], time.time() + token["expires_in"]

conf = {
    "bootstrap.servers": os.environ["KAFKA_BOOTSTRAP"],   # <broker>
    "security.protocol": "SASL_SSL",
    "ssl.ca.location": CA_FILE,
    "sasl.mechanism": "OAUTHBEARER",
    "oauth_cb": fetch_token,
}
```

Publishing and reading work exactly as shown in
[Prepare your code, section 2](Prepare-your-code#2-connect-to-kafka-with-a-token),
with this `conf`. As there, always check the delivery result when you
publish.

### Java (Spring Boot)

<details>
<summary>Show the Java example</summary>

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

```yaml
# application.yml
spring:
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP}
    properties:
      security.protocol: SASL_SSL
      ssl.truststore.type: PEM
      ssl.truststore.location: ${KAFKA_CA_FILE}
      sasl.mechanism: OAUTHBEARER
      sasl.login.callback.handler.class: >
        org.apache.kafka.common.security.oauthbearer.secured.OAuthBearerLoginCallbackHandler
      sasl.oauthbearer.token.endpoint.url: ${KAFKA_TOKEN_URL}
      sasl.jaas.config: >
        org.apache.kafka.common.security.oauthbearer.OAuthBearerLoginModule required
        clientId="${KAFKA_CLIENT_ID}"
        clientSecret="${KAFKA_CLIENT_SECRET}";
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
    consumer:
      group-id: ${KAFKA_GROUP_ID}
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
```

On **pilot**, Java also needs `ca.crt` for the token address, and it looks for it
only inside `sasl.jaas.config`. Add two settings there, before the `;`:

```yaml
        clientSecret="${KAFKA_CLIENT_SECRET}"
        ssl.truststore.type="PEM"
        ssl.truststore.location="${KAFKA_CA_FILE}";
```

</details>

### Go

Use the Go example in
[Prepare your code, section 2](Prepare-your-code#2-connect-to-kafka-with-a-token)
and add TLS with `ca.crt` for the broker connection (`kgo.DialTLSConfig`). On
**pilot**, use `ca.crt` also in the HTTP client that fetches the token.

> **Never switch off certificate verification**, not even for a test. If the
> certificate is refused, the fix is to point your client at the right
> `ca.crt`.

---

## 5. Use the right topics

This works the same as for components hosted at NTUA. See
[Prepare your code, section 3](Prepare-your-code#3-use-the-right-topics) for:

- which topic each of your *Inputs* comes from,
- publishing your *Outputs* to the topics agreed in the NTUA reply,
- choosing a group id for each reader: your Component ID, then what the
  reader does, e.g. `xyz-detector`.

---

## 6. Test end to end

1. Publish one test message to a topic you own.
2. Read it back, or ask the team of the component that reads it to confirm
   they received it.

Only then is the integration done. Tell the NTUA team by replying to your
onboarding email thread.

---

## Running in your own Kubernetes cluster

<details>
<summary>Show how to hand the credentials to your containers</summary>

Create two Secrets in your namespace, one for the credentials and one for
the certificate:

```bash
kubectl create secret generic dnavio-kafka-credentials -n <your namespace> --from-literal=client-id=<your client id> --from-literal=client-secret=<your client secret>
```

```bash
kubectl create secret generic dnavio-ca -n <your namespace> --from-file=ca.crt
```

Use them in your Deployment:

```yaml
      containers:
        - name: your-app
          image: your-image:tag
          env:
            - name: KAFKA_BOOTSTRAP
              value: "<broker>"
            - name: KAFKA_TOKEN_URL
              value: "<keycloak>/realms/d-navio/protocol/openid-connect/token"
            - name: KAFKA_CA_FILE
              value: /etc/dnavio-ca/ca.crt
            # Pilot only, for the Python example:
            # - name: KEYCLOAK_CA_FILE
            #   value: /etc/dnavio-ca/ca.crt
            - name: KAFKA_CLIENT_ID
              valueFrom:
                secretKeyRef: { name: dnavio-kafka-credentials, key: client-id }
            - name: KAFKA_CLIENT_SECRET
              valueFrom:
                secretKeyRef: { name: dnavio-kafka-credentials, key: client-secret }
          volumeMounts:
            - name: dnavio-ca
              mountPath: /etc/dnavio-ca
              readOnly: true
      volumes:
        - name: dnavio-ca
          secret:
            secretName: dnavio-ca
```

</details>

---

## Good to know

- **One identity per role.** Containers with the same job can share one.
  Never share a client id and secret with another team.
- **Use only the topics agreed with you.** Where an access rule protects a
  topic, publishing without permission fails with
  `TOPIC_AUTHORIZATION_FAILED`.
- **Don't store tokens.** The Kafka library fetches a new one every 5 minutes
  by itself.
- **The platform can be briefly unavailable**, for example during an update.
  Let your client retry instead of stopping: Kafka libraries do this by
  default.
- **Does your component have its own page where people log in?** That is set
  up separately; see the
  [SSO integration guide](https://github.com/D-NAVIO-Project/d-navio-platform/blob/main/docs/sso-partner-integration.md)
  and tell the NTUA team.

---

## Checklist

- [ ] Client id, secret, `ca.crt` and both addresses received and stored safely
- [ ] Broker and Keycloak reachable from your server
- [ ] Token obtained by hand
- [ ] Kafka client connects with `SASL_SSL` and `OAUTHBEARER`
- [ ] Topic names and group ids set from the NTUA reply
- [ ] Test message published and received

---

**Stuck?** See [Troubleshooting](Troubleshooting), or email
[wp4@d-navio.eu](mailto:wp4@d-navio.eu).
