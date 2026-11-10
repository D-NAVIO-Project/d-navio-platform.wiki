*[Home](Home) → **Glossary***

The words this guide uses, in plain terms.

## Your component

| Word | Meaning |
|---|---|
| **Component** | One D-NAVIO tool, as described in one Component & Interfaces Specification. |
| **Component ID** | The component's short name from the specification, e.g. `XYZ`. In lowercase (`xyz`) it starts the name of everything you create on the platform. |
| **Specification** | The *D-NAVIO Component & Interfaces Specification* you filled in: your containers, inputs, outputs and resources. |
| **Container** | One part of your component that runs as its own program, e.g. `xyz-inference-api`. The specification calls it an *internal container / pod*. |
| **Image** | The packaged program a container is started from. |
| **Dockerfile** | The recipe that says how to build an image from your code. |
| **Hosted Location** | Where your component runs: at NTUA, at your own premises, or both. |

## Exchanging data

| Word | Meaning |
|---|---|
| **Message broker / Kafka** | The service through which components exchange messages. Kafka is the software; "message broker" is its role. |
| **Topic** | A named stream of messages, e.g. `dnavio.dml.telemetry.normalized`. The specification calls it a *channel*. |
| **Publish** | Send a message to a topic. Kafka calls this *produce*. |
| **Read** | Receive messages from a topic. Kafka calls this *consume*. |
| **Producer / consumer** | The part of your code that publishes / reads. |
| **Group id** (*consumer group*) | The name a reader gives itself, e.g. `xyz-detector`. Kafka uses it to remember how far that reader has read. |
| **Key** | A value sent with a message, e.g. a vessel id. Messages with the same key are read in the order they were published. |
| **Kept for** (*retention*) | How long a topic keeps its messages before deleting them. |

## Identity and security

| Word | Meaning |
|---|---|
| **Keycloak** | The platform's identity service. It checks who a component is and issues tokens. |
| **Identity** | What a component uses to prove who it is: a **client id** (e.g. `svc-xyz`) and a **client secret**. |
| **Token** | A short-lived proof of identity, valid for 5 minutes. Your Kafka client gets it from Keycloak and renews it on its own. |
| **OAUTHBEARER** | The name, in Kafka settings, of logging in with such a token. |
| **Secret** | A value that must stay private, such as a client secret. Also the protected place on the platform where such values are kept. |
| **`ca.crt`** | The D-NAVIO certificate. Components at your premises use it to check that they really talk to the platform. |
| **Access rule** | A rule that says which identity may publish to a topic. |

## Running at NTUA

| Word | Meaning |
|---|---|
| **Route 1 / Route 2** | The two ways to describe your containers: a values file, or your own chart. |
| **Values file** | `deploy/dnavio-values.yaml`: a short list of your containers and their settings (route 1). |
| **Chart** (*Helm chart*) | A set of Kubernetes templates that describe how to run containers (route 2). |
| **Kubernetes** | The system that runs the containers on the platform. |
| **Deploy pipeline** | `.github/workflows/dnavio-deploy.yml`: the file that builds and deploys your containers on every push. |
| **Pipeline version** | Which version of the shared pipeline to use. The NTUA reply tells you. |
| **Health check** | A web path or a command that succeeds when your container works. The platform uses it to know when a container is ready and to restart it if it hangs. |
| **Memory limit** | The most memory one container may use. Above it, the container is restarted. |
| **Memory allowance** | The total memory agreed for all your containers together. |
| **Environment variable** | A named setting handed to your program when it starts, e.g. `KAFKA_BOOTSTRAP`. |
| **dev / pilot** | The two environments. *dev* is for testing and integration, *pilot* for the pilot runs. Each has its own Kafka, Keycloak and secrets. |
