*Step 2 of 4 · [Home](Home) → [How the platform works](How-the-platform-works) → **Request access** → your path*

Before you write any deployment files, ask the NTUA team to set you up. They
read your specification, create your identities and topics, and reply with
the names you need for the next steps.

---

## What to do

1. **Complete your Component & Interfaces Specification** (one per component).
2. **Email it to [wp4@d-navio.eu](mailto:wp4@d-navio.eu)** with the short
   form below. Subject: `D-NAVIO onboarding request — <Component ID>`.
3. **Wait for the reply** before you continue. It contains the names you need
   on the next pages.

> Never put passwords, tokens or secrets in the email or the specification.

---

## The form

Copy this into your email and fill it in:

```text
Component ID:       (from the specification, e.g. XYZ)
Specification:      (attached, or its SharePoint path)
Technical contact:  (name, email)
Repository:         (hosted at NTUA only: your repository in the D-NAVIO-Project GitHub organisation)

Identities — one per role: name — which containers use it
  - svc-...

Topics you publish — topic name — Output ID(s) — how long messages must be kept
  -

Third-party credentials needed (names only, never values):
Notes:
```

### How to fill it in

| Field | What to write |
|---|---|
| **Component ID** | As in your specification. In lowercase it becomes the prefix of everything you create, so keep it short and don't change it later. |
| **Technical contact** | The person who will do the integration. The reply goes to them. |
| **Repository** | Only for containers hosted at NTUA. They are built and deployed from a repository in the `D-NAVIO-Project` GitHub organisation. If you don't have one yet, say so and the NTUA team creates it. |
| **Identities** | One per **role**, named `svc-<role>`, e.g. `svc-xyz`. Containers that publish and read the same topics can share one identity. Give a container its own identity only if it needs different access. |
| **Topics you publish** | One per channel in your specification (*Connection to Message Broker and channel used*). Name them `dnavio.<component id>.<what>.<detail>`, e.g. `dnavio.xyz.faults.detected`, and use the same names in the specification. Add how long messages must be kept. |
| **Third-party credentials** | Names of keys your code needs from outside D-NAVIO, e.g. a weather API key. Names only; how to send the values is agreed with the NTUA team. |

You don't need to list anything else. The NTUA team takes the rest from your
specification: where the component is hosted, its containers and resources,
the topics you read (your *Inputs*), and your message formats (*Format &
example*).

### Example

```text
Component ID:       XYZ
Specification:      attached (D-NAVIO_Component&Interfaces_Specification_XYZ-ExampleInstitute.docx)
Technical contact:  Jane Doe, jane.doe@example.org
Repository:         D-NAVIO-Project/xyz

Identities — one per role: name — which containers use it
  - svc-xyz — xyz-inference-api, xyz-detector

Topics you publish — topic name — Output ID(s) — how long messages must be kept
  - dnavio.xyz.faults.detected — XYZ.out.01 — 30 days

Third-party credentials needed (names only, never values): none
Notes:
```

---

## What happens next

The NTUA team reviews your request. They may come back with questions, for
example about a topic name or about memory. Then they create your identities
and topics on the **dev** environment and reply with what you need:

| The reply tells you | Example | You use it in |
|---|---|---|
| Your identities | `svc-xyz` | Your component's settings |
| The topics you may publish to | `dnavio.xyz.faults.detected` | Your code |
| The topics you may read | `dnavio.dml.telemetry.normalized` | Your code |
| Your memory allowance *(hosted at NTUA)* | 512Mi in total | Your values file |
| The version of the shared pipelines *(hosted at NTUA)* | given in the reply | Your deploy pipeline |

**Keep this reply at hand.** The next pages refer to it.

**Hosted at your premises:** the reply confirms the approval. Your secret,
the broker address and the certificate are sent separately, through a private
channel agreed with you.

---

## Changing something later

Need a new topic, another identity or more memory? Reply to the same email
thread, and update your specification to match. Nothing changes on the
platform until the NTUA team confirms.

---

**Next:** continue with your path, from the *Hosted Location* in your
specification:

- **NTUA premises** → [Hosted at NTUA](Hosted-at-NTUA)
- **Local premises** → [Hosted at your premises](Hosted-at-your-premises)
- **Both** → do *Hosted at NTUA* for the containers that run at NTUA, and
  *Hosted at your premises* for the others.
