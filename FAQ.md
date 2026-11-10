*[Home](Home) → **FAQ***

## Getting started

**Do I have to host my component at NTUA?**
No. It can run at NTUA, at your own premises, or partly in both. Write your
choice as *Hosted Location* in your specification.

**Where do I start?**
On the [Home](Home) page, under *Start here*. The first action is to
[request access](Request-access).

**Do I need to know Kubernetes?**
Not on route 1, where you describe your containers in one short file. Route 2
is for partners who already have a Helm chart. See
[Choose your route](Hosted-at-NTUA#choose-your-route).

**The platform runs Kubernetes. Why do I need Docker?**
Only to build and test your image on your own machine. The platform builds
the image from your Dockerfile and Kubernetes runs it.

**Can I keep using my Docker Compose file?**
For work on your own machine, yes. On the platform, containers are started
from your values file or chart, not from Compose. Remove any Kafka, Redpanda
or Keycloak from what you deploy.

**My code is not in Python, Go or Java. Can I still connect?**
Yes, with any Kafka client library that supports `OAUTHBEARER`.

## Data and topics

**What format must my messages have?**
The common format is still being agreed between the partners. Until then,
describe your messages in the *Format & example* of your specification. See
[What a message looks like](How-the-platform-works#what-a-message-looks-like).

**Can I create a topic myself?**
No. Topics are created by the NTUA team, so that names and retention stay
consistent. Ask in your [access request](Request-access), or later in the
same email thread.

**Can two components publish to the same topic?**
No. Each topic has one publisher, and the topic name says who it is. If two
components produce the same kind of data, each gets its own topic.

**Who can read what I publish?**
Any D-NAVIO component with an identity, unless an access rule restricts the
topic. If a topic must be restricted, say so in your access request.

**How long are messages kept?**
It depends on the topic: live telemetry for up to 7 days, failure records
indefinitely. For your own topics, you say how long in your access request.

**How do I get data that is older than a topic keeps?**
From the component that holds it. For pilot data that is the Data Management
Layer (T4.2). Mark the input as *Historical Pilot Data* in your specification
and mention it in your access request.

**How big can a message be?**
Up to 1 MB. Keep large files in your own storage and send a reference.

**Can my component have its own database on the platform?**
No. On the platform, only the Data Management Layer (T4.2) runs databases. If
your component must keep data, say so in your access request.

## Identities and security

**Who creates my identity, and when?**
The NTUA team, after approving your access request. The reply tells you its
name.

**Will I ever see my secret?**
Hosted at NTUA: no, the platform hands it to your containers. At your
premises: yes, the NTUA team sends it to you through a private channel.

**I lost my secret, or it may have leaked. What now?**
Email the NTUA team straight away. They replace it. Never send a secret by
email, not even the old one.

**What happens if Keycloak is unavailable?**
Components that are already connected keep working. New connections cannot
be made until Keycloak is back, because they need a fresh token. Kafka
clients retry on their own.

**Can I use my own login system instead of Keycloak?**
Not for the message broker. It accepts only tokens from the D-NAVIO Keycloak.

**Do the people in my team need Keycloak accounts?**
Not for connecting a component. Accounts for people who log in to a D-NAVIO
page are set up separately; tell the NTUA team if your component has such a
page.

## Running at NTUA

**Can I log in to the platform's servers?**
No, the pipeline run shows whether your containers
started, and their logs.

**How do I see my container's logs?**
Set `logs: true` in the deploy pipeline. After each deploy, open the
**deploy** job and expand **Pod logs**. When a deploy fails, the logs are
under **Diagnostics**.

**How much memory can I use?**
The NTUA reply gives your memory allowance. The platform is one shared
machine, so allowances are tight. If you need more, reply to your onboarding
email thread before you raise the numbers.

**Does the platform have GPUs?**
Not in the standard setup. Write what you need in your specification, and the
NTUA team confirms what is possible.

**Can other people reach my container from the internet?**
Not by default. Containers are reachable only inside the platform. If yours
has its own page or an API used from outside, say so in your specification.

**When does my component move from dev to pilot?**
When it works on dev and the move is agreed with the NTUA team. Pilot has its
own identities and secrets.

**How do I undo a bad deploy?**
Revert the commit and push. The previous version is built and deployed again.
See [Afterwards](Deploy-and-check#afterwards).

## Changes and contact

**I need another topic, another identity or more memory.**
Reply to your onboarding email thread, and update your specification to
match.

**Something on these pages is wrong or unclear.**
Tell us: [wp4@d-navio.eu](mailto:wp4@d-navio.eu).

**My question is not here.**
Check [Troubleshooting](Troubleshooting), or email
[wp4@d-navio.eu](mailto:wp4@d-navio.eu) with your Component ID in the
subject.
