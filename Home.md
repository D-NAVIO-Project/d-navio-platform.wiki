# D-NAVIO Platform — Partner Guide

The D-NAVIO platform is where the project's components meet. It runs at NTUA
and gives every component two things:

- **A message broker (Kafka)** — components publish their outputs to named
  channels, called **topics**, and read other components' outputs from them.
- **An identity service (Keycloak)** — every component gets its own identity.
  Before it can use the broker it proves who it is and receives a short-lived
  access token, like a visitor badge.

Your component can run **on the platform at NTUA**, or **at your own premises**
and connect from there. You can publish and read on agreed
topics, with your own identity.

```
   your component                    D-NAVIO platform (NTUA)
  ┌──────────────┐    1. identity   ┌──────────────────────────────┐
  │              │ ───────────────► │  Keycloak  → token (5 min)   │
  │              │    2. token      │                              │
  │              │ ◄──────────────► │  Kafka  → topics             │ ◄──► other D-NAVIO
  └──────────────┘    3. publish /  └──────────────────────────────┘      components
                         read data
```

---

## Start here

Follow the pages in this order. Each page ends with what to do next.

| | Page | What you do there |
|---|---|---|
| 1 | [How the platform works](How-the-platform-works) | Understand topics, identities and where data lives |
| 2 | [Request access](Request-access) | Send your Component & Interfaces Specification and a short form, then **wait for NTUA's reply** — it contains the names you need next |
| 3 | **Your path**, from the *Hosted Location* in your specification: | |
| | ↳ [Hosted at NTUA](Hosted-at-NTUA) | Prepare your code, describe your containers (a short settings file, or your own Helm chart), add the deploy pipeline, deploy |
| | ↳ [Hosted at your premises](Hosted-at-your-premises) | Connect your component to the broker from your own environment |
| 4 | [Troubleshooting](Troubleshooting) | When something does not work |

**Hosted Location "Both"?** Follow *Hosted at NTUA* for the containers that run
at NTUA, and *Hosted at your premises* for the others.

**Not sure what a word means?** See the [Glossary](Glossary). Common questions
are in the [FAQ](FAQ).

---

## Before you start

- [ ] Your **Component & Interfaces Specification** is filled in (one per component).
- [ ] You have identified your **Component ID** (the short name in your specification),
      e.g. `XYZ`. Everything you create on the platform starts with it.
- [ ] **Hosted at NTUA only:** you have a GitHub account, and your code is (or
      will be) in a repository in the `D-NAVIO-Project` organisation. If you
      have none yet, say so in your access request and NTUA creates it.

---

## Who does what

| You | The NTUA team |
|---|---|
| Fill in the specification and the access request | Review the request |
| Write your component and its container images | Create your identities, topics and access rules |
| Describe your containers in a short settings file (hosted at NTUA) | Run the platform, the build machine and the deployment pipelines |
| Publish and read only on the topics agreed with you | Send you credentials privately (hosted at your premises) |
| Tell us when something changes (new topic, more memory) | Keep the platform and these pages up to date |

---

## Good to know

- **No passwords in email, GitHub or your specification.** 
- **Examples use a made-up component** with Component ID `XYZ` — replace `xyz`
  with your own Component ID.
- **Pilot data stays with its owner.** Live data reaches you through topics;
  history comes from the Data Management Layer (T4.2).

---

**Questions?** Email the NTUA team at [wp4@d-navio.eu](mailto:wp4@d-navio.eu), subject
`D-NAVIO platform — <your Component ID>`.
