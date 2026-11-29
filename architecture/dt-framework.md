# Digital Twin Framework — Architecture

**Moved.**  The architecture of the framework, now the package
`radical.doppelganger`, is documented with its code:

**<https://radicaldoppelganger.readthedocs.io/en/latest/develop/architecture/>**

That page covers the layering on ROSE, AsyncFlow, Rhapsody and ORBIT
(including Rhapsody's two roles in the service and ORBIT's several),
the runtime, the streams and their backends, the `dt` service plugin
and the ROSE integration, checked against the code.  The stack itself
is on [The stack](https://radicaldoppelganger.readthedocs.io/en/latest/overview/stack-map/),
and what v1 does not do on
[Status and limits](https://radicaldoppelganger.readthedocs.io/en/latest/overview/status-and-limits/).

This file keeps only what is specific to AmSC and was deliberately not
moved.  The earlier draft is in git history.

## AmSC vocabulary and the code

The AmSC design used terms the code does not.  How they map:

| AmSC term | In `radical.doppelganger` |
|---|---|
| capability (typed input → output contract) | an input → output `DataType` pair; at most one investigator or agent serves each |
| capability graph | the twin's `DTRuntime` graph, built by `add_*` calls; there is no separate spec, builder or stream resolver |
| model investigator | `ModelInvestigator` |
| learner loop | `StreamingLearnerInvestigator`, a ROSE `StreamingActiveLearner` inside an investigator |
| science agent, model selector | `SciAgent` and its model selection task |
| cross-model learner | not a separate abstraction: an agent's selection task and its arguments (`update_model_selector`) |
| event source | a sensor component inside the twin, or an external producer on a channel (`ChannelPublisher`, `add_input`) |
| inference loop | the investigator's inference task, run by the twin per input; not a separate edge process |
| SPLIT / AGGREGATE | `SplitTask`, data joins and barriers |
| DT-as-a-service (broker-hosted profile) | the `dt` ORBIT plugin; the interactive profile is a local `DTRuntime` |

Broker-hosting remains the managed offering in the AmSC context: the
twin gets the broker's lifetime and reachability, and the plugin's HTTP
routes are the hook for an AmSC portal.

## Gap register: status

The draft's gap register, against the framework's `devel` branch
(2026-11):

| # | Piece | Status |
|---|---|---|
| G1a | pub/sub frontend | done: `PubSubClient` over a `PubSubBackend` seam |
| G1b | ORBIT pub/sub backend | done, without replay or delivery acks (at most once, no history) |
| G2 | cross-model learner | partly: agents select per input; no cross-architecture metric normalisation, no effort reallocation |
| G3 | selector schema and publish path | partly: selector arguments are set in process, not sent as a versioned message |
| G4 | science agent runtime | done: `SciAgent` |
| G5 | model investigator abstraction | done, without registry lineage |
| G6 | inference task template, `ModelPublished` with registry refs | open |
| G8 | capability graph spec, builder, resolver | open: graphs are built by API calls |
| G9 | ROSE consumability | open: ROSE is pinned to commit 64330d9 (PR #98) |
| G10 | declarable data locality | open |
| G11 | DT-as-a-service hosting | done as the `dt` plugin; twins run on the plugin host's event loop, not in a process per session |
| G12 | A2A adapter | open |

## Pub/sub at DOE sites

The draft compared backends for the edge streams.  The framework chose
ORBIT eventing (`DT_STREAM_BACKEND=orbit`): every endpoint already
reaches the broker over one outbound WSS connection, so the streams
need no further egress.  The alternatives remain the fallback if that
path cannot meet a requirement:

| Option | Semantics | DOE-site concern |
|---|---|---|
| Redis Streams (not plain pub/sub) | persistence, ack, replay | raw TCP 6379 egress unverified at OLCF and ALCF; may need a WSS-speaking relay |
| Kafka, MQTT, NATS | standard ecosystem; Kafka heavy, MQTT weaker on replay | one more service to run at or near the edge; no egress advantage |

## Open questions

1. **External broker:** is there a requirement (throughput, third-party
   subscribers) the ORBIT path cannot meet, which would force Redis
   Streams or similar?
2. **Selector semantics:** argmax per capability, weighted blend, or
   contextual selection?
3. **Model registry:** publish models as MLflow references
   (`use-cases/AMSC-MLFLOW-SETUP.md`) and move the bytes out of band,
   rather than publishing model parameters.
4. **Declarative spec:** a YAML graph spec extending the `rose/spec`
   pattern one level up (sources, capabilities, agents, graph,
   deployment, tracking), cast over the working API rather than ahead
   of it.  Capability contracts would double as A2A agent-card material
   (G12).

## Diagrams

`diagrams/` holds the lifecycle and sequence diagrams of the draft.
They show the design before implementation: a YAML submission path, an
SSE status stream and twin states the code does not have.  The code's
twin lifecycle is `initializing → ready → running → stopped | failed`.
