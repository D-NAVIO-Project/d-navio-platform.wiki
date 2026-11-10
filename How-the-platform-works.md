*Step 1 of 4 · [Home](Home) → **How the platform works** → [Request access](Request-access) → your path*

This page explains the few ideas the rest of the guide builds on. Nothing to
install or set up yet.

---

## The short version

1. Components **don't talk to each other directly**. They publish messages to
   **topics** on the message broker (Kafka), and read the topics they need.
2. Every component has an **identity**. It exchanges it for a short-lived
   **token** at Keycloak, and shows the token to Kafka.
3. **Data stays with its owner.** Live data reaches you through topics;
   history comes from the component that holds it.
4. Everything you create is **named after your Component ID**, so components
   never collide.

The rest of this page explains each one.

---

## 1. Topics: how components exchange data

Think of Kafka as a set of shared notice boards. Each board is a **topic**
with a fixed name, for example `dnavio.dml.telemetry.normalized`.

```
  T4.2 (DML)  ──publish──►  dnavio.dml.telemetry.normalized  ──read──►  your component
                                                             ──read──►  another component
```

- **One producer per topic.** Only the component that owns a topic publishes
  to it. Topic names say who that is: `dnavio.<producer>.<what>.<detail>`,
  e.g. `dnavio.xyz.faults.detected` is published by component XYZ.
- **Any number of readers.** Reading does not remove a message.
- **Each reader keeps its own place.** Your reader uses a name (a *consumer
  group*, e.g. `xyz-detector`), and Kafka remembers how far that name has
  read. If your component restarts, it continues where it stopped.
- **Messages are kept for a while, then deleted.** How long depends on the
  topic: live telemetry for up to 7 days, failure records indefinitely.
- **Order is kept per key.** Messages with the same key (e.g. the same
  `vessel_id`) are read in the order they were published.

### What a message looks like

> **To be completed.** The common message format for all components is still
> being agreed between the partners. This section will describe it once it is
> final.
>
> Until then: describe your messages in the *Format & example* of your
> specification, and write your code against the *Format & example* of the
> components you read from. Your own topics' formats are confirmed when you
> [request access](Request-access).

Messages should stay small (Kafka's limit is 1 MB). Large files — models,
datasets — stay in your own storage; a message can carry a reference to them.

---

## 2. Identities: how components prove who they are

Keycloak works like a badge office; Kafka is the guarded door.

```
 your component            Keycloak                     Kafka
      │  1. identity ───────►  │                            │
      │  ◄────── 2. token      │                            │
      │          (5 minutes)   │                            │
      │  3. token + "read topic X" ───────────────────────► │  4. checks the token
      │  ◄──────────────────────────────────── 5. data ──── │
```

1. Your component has an **identity**: a client id (e.g. `svc-xyz`) and a
   secret. The NTUA team creates it for you.
2. Your component sends them to Keycloak and receives a **token** valid for
   5 minutes.
3. It connects to Kafka with the token (in Kafka settings this is called
   **OAUTHBEARER**).
4. Kafka checks that the token is genuine and not expired.
5. Kafka applies the access rules for your identity, e.g. which topics you
   may publish to.

Before the 5 minutes are up, the Kafka client library fetches a new token on
its own.

**Where the secret is kept:**

- **Hosted at NTUA:** nobody sees it. The platform hands it to your containers
  as an environment variable.
- **Hosted at your premises:** the NTUA team sends it to you through a private
  channel, and you keep it in your own secret store.

Never put a secret in email, GitHub or your specification.

---

## 3. Where data lives

| Data | Where you get it |
|---|---|
| Live pilot data (ship telemetry) | Topic `dnavio.dml.telemetry.normalized`, published by T4.2's Data Management Layer |
| Another component's outputs | That component's topics |
| History older than a topic keeps | From the component that holds it — for pilot data, T4.2's query service |
| Data your component must keep | Agreed with the NTUA team. On the platform, only the Data Management Layer (T4.2) runs databases; say what you need in your access request. |

---

## 4. Names start with your Component ID

All components share one platform, so everything you create carries your
Component ID in lowercase. For Component ID `XYZ`:

| What | Name |
|---|---|
| Containers | `xyz-inference-api`, `xyz-detector` |
| Topics you publish | `dnavio.xyz.faults.detected` |
| Consumer groups | `xyz-detector` |
| Identity | `svc-xyz` |

---

## 5. Two environments: dev and pilot

| | dev | pilot |
|---|---|---|
| Used for | Testing and integration | The pilot runs |
| Your identity | `svc-xyz`, with its own secret | `svc-xyz`, with a **different** secret |

Each environment has its own Kafka and Keycloak, so a dev secret does not
work on pilot. Components go to dev first and move to pilot once they work
there.

---

**Next:** [Request access](Request-access) — send your specification and the
short form, and the NTUA team sets up your identity and topics.
