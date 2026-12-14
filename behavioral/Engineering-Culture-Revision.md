# Lambda engineering culture interview
## Saurabh’s last-minute revision sheet · Ankur Goyal · 60 minutes

### If you have two minutes

| What Ankur is assessing | First story | Opening cue |
|---|---|---|
| Product and business judgment | RapidAI database choice | “We had three to four months to ship, and the database had to work both in AWS and inside a hospital.” |
| Agency with context | RapidAI releases | “Once we were live in multiple regions, a release could take four to six hours. Supporting those upgrades showed me where the handoffs were breaking down.” |
| Accountability under failure | First hospital deployment | “I underestimated what it would take for a hospital to approve every outbound connection our platform needed.” |
| Influence without authority | Distributed tracing | “A study crossed several teams’ services. My team could instrument its piece, but the services team needed to follow the whole study.” |

Start with the customer or operator. Name the decision you personally owned. Explain why another reasonable option lost. Close with the observed outcome. Give the interviewer room to ask how.

### Find a story by question

| # | When asked about… | Use this story and emphasize… |
|---|---|---|
| 1 | Disagreeing with a technical decision | **S3 vs. Xtension.** Explain the technical reason you preferred S3 and how you raised it. The RapidAI database evaluation is a backup only if someone actually advocated a different choice. A request to evaluate vendors alone is not a disagreement. |
| 2 | Disagreeing and committing after losing | **Same Xtension decision, different emphasis.** Briefly state your recommendation, then spend most of the answer on what you did with the Xtension team after management chose that path. Fill in the business reason and one concrete integration result. |
| 3 | A production incident you led | **Virginia upload failures.** Compare affected and healthy customers → identify geographic pattern → escalate a specific Global Accelerator hypothesis → AWS confirms and fixes. Prepare who owned updates and how you verified recovery. Claim the incident-lead role only if you held it. |
| 4 | A mistake you made | **First hospital egress requirements.** You understood the need for allowlisting but underestimated the cumulative approval burden. First deployment took weeks; the team consolidated destinations for subsequent deployments. |
| 5 | Deciding under ambiguity | **RapidAI database selection.** New platform, uncertain growth, three-to-four-month deadline. Define success criteria, test third-party compatibility and multi-region behavior, forecast demand, decide. |
| 6 | Influencing peers without authority | **OpenTelemetry.** Show how you brought RMA, RDV and platform teams into the POC, lowered adoption effort and used common conventions. Add one actual exchange that affected the rollout. |
| 7 | Mentoring or growing an engineer | **Training engineers on customer support during Navigator Pro.** Describe one person’s starting point, the coaching you gave and what they later handled independently. Migration and tracing are alternatives if you recall a clearer example of growth. |
| 8 | Simplifying something complex | **Model orchestration.** Common study steps stayed in the parent workflow; the model team packaged and registered a model-specific sub-workflow. A new model could ship independently of a platform release. |
| 9 | Handling conflicting priorities | **Navigator Pro and live hospital escalations.** Keep supporting deployed clusters while delivering the radiology product for RSNA. Train engineers to share support calls, equip Services with debugging tools, and use the time gained to design and deliver with the team. |
| 10 | A system you’d design differently | **ZEDEDA migration rollback.** The old cluster was available at cutover. Once PostgreSQL accepted new writes, switching back risked losing them. Explain how you would keep a fallback current if tighter downtime requirements justified the complexity. |
| 11 | Customer constraints changing a decision | **OTel rollout after the first hospital experience.** Preserve the existing approved cloud endpoint and route traces centrally. The customer avoided another firewall approval. |
| 12 | Taking initiative outside your assigned work | **CI/CD.** You saw recurring failures while supporting releases, defined configuration ownership and redesigned delivery with Argo CD. Explain how you involved the DevOps team that owned infrastructure. |
| 13 | A peer changing your mind | **Personal example still needed.** Recall your original view, the specific evidence a peer supplied, and the decision you changed. Xtension fits only if your own judgment changed; accepting management’s call answers question 2. |

### Speaking cards

**RapidAI · Database choice.** I defined requirements, contacted vendors and built a multi-region test service. During evaluation, application-level retry requirements, a partition-related compatibility blocker, cost and on-prem footprint mattered. I recommended PostgreSQL and separated platform data from Conductor and Orchestra storage. The platform has operated for roughly four years; Conductor’s hot path later moved to ElastiCache. **Expect:** What happened to authoritative writes during regional failure? Be ready with the actual recovery arrangement. Quote the estimated $250K only if you can explain the period and topology.

**RapidAI · First hospital.** “We could explain every URL individually. I missed what approving roughly twenty destinations meant for one hospital.” The services team spent weeks coordinating the first rollout. Consolidating access to a few endpoints made later egress approvals smoother. **Expect:** What did you personally do after recognizing the problem? Name the action you actually took. The OTel rollout demonstrates how the lesson changed a later decision.

**RapidAI · Tracing.** Start with one delayed study. Engineers could spend roughly 30 minutes locating the failing step across edge and cloud logs. You proposed tracing, obtained leadership support, built abstractions and a POC, evaluated vendors and aligned teams on tracing conventions. Reusing the approved endpoint simplified rollout. Instrumented workflows now let services engineers locate the failing step in one view; adoption is ongoing. **Expect:** What did another team ask you to change? Keep the 30 minutes tied to locating the step.

**RapidAI · Releases.** Developers owned service settings, CI owned image tags, SREs owned environment overrides, and infrastructure supplied both ordinary values and secrets. Use one database credential handoff to illustrate the change: define the dependency, agree on the secret reference, then have the chart consume that reference. You designed the GitOps structure and deployment flow. Your estimate is over 50% less deployment time, with fewer release incidents. **Expect:** How did you measure elapsed time or engineering effort?

**RapidAI · Incident.** “I noticed that the intermittent upload failures clustered around Virginia.” Explain what observation narrowed the search, what evidence went to AWS and what confirmed recovery for the customer. **Backup:** Successful early chunks followed by 401s led the team to an unavailable NTP server and clock drift. NTP monitoring followed. Keep the separate customer firewall incident distinct.

**RapidAI · End-to-end HA.** “The hospital sends a study and needs a result it can see.” Prioritize ingestion, processing and viewer delivery; configuration changes could wait. Multi-node edge, regional failover and viewer-team coordination addressed different parts of that journey. Your concrete investigation involved keeping upload chunks on the same backend pod by exposing pod endpoints to Kong. **Expect:** What did the hospital experience during a retry or failover?

**RapidAI · Orchestration and product delivery.** Use independent model releases for simplification. For a customer-facing feature, use clinician-approved delivery to PACS: approval in East made a batch eligible for a hospital polling West. You built the database-backed work queue, transactional claims and retry handling. **Expect:** What happened if PACS received a result but its acknowledgement was lost?

**ZEDEDA · Migration.** You inherited Cassandra. You evaluated per-deployment traffic and projected five-year demand. Device, network, storage and application relationships needed transactions and flexible queries. You recommended PostgreSQL, built the conversion layer and rehearsed on production backups. At cutover the team stopped traffic, drained Kafka, migrated, validated and reopened traffic. Roughly 25 services were involved. **Expect:** Where did safe rollback end? Keep any proposed change-stream approach explicitly hypothetical.

**ZEDEDA · Heartbeats and control plane.** For a platform overview, follow one device through identity, enrollment, configuration polling and status reporting. For an initiative story, zoom in: repeated healthy pings were driving relational writes. You moved last-seen updates to Redis and published state transitions through Kafka. Routine heartbeats stopped consuming a database write each. **Expect:** What symptom improved? Use the observation you remember.

**RapidAI · Navigator Pro before RSNA.** Existing hospitals needed help with a newly deployed platform while the first radiology product had a fixed conference date. I was spending roughly half my time on customer calls. I trained engineers to help with support and built debugging tools for the services team. That created time for me to design Navigator Pro and build it with other engineers. We continued handling escalations and demonstrated the product at RSNA that year. **Expect:** What did you still handle yourself? For mentorship, give a specific example of feedback and what the engineer did afterward.

## Detailed story bank and interview follow-ups

Use the cards above for the opening answer. Come here when the interviewer asks what happened next, who made the decision, or how you know it worked. The questions are practice prompts. A question about an outcome or a safeguard does not imply it happened.

**RapidAI:** 1 database selection · 2 Conductor scaling · 3 end-to-end HA · 4 first hospital · 5 tracing · 6 releases · 7 model workflows · 8 Navigator Pro delivery · 9 RSNA priorities · 10–14 customer incidents · 15 Xtension decision.

**ZEDEDA and people development:** 16 IAM · 17 onboarding and security · 18 configuration · 19 heartbeat and logs · 20 database migration · 21 backpressure · 22 mentoring.

### 1. RapidAI — Choosing databases for the edge-cloud platform

A small engineering team in India had responsibility for selecting the technology and delivering V1 in three to four months. The platform had to run in the cloud and at hospitals. The CTO encouraged you to evaluate modern databases. You defined the problem and success criteria, contacted CockroachDB and YugabyteDB, and compared them with PostgreSQL. You wanted transactional consistency, a PostgreSQL-compatible query interface, multi-region availability, compatibility with Conductor and Orchestra, a manageable on-prem footprint, and a deployment that could meet the company’s healthcare compliance requirements.

You wrote a test service that generated traffic against CockroachDB to explore regional placement, latency and throughput. You examined its range-based architecture, leaseholders, quorum replication and what application-visible transaction retries would mean for third-party software you could not change. PostgreSQL wire compatibility alone did not establish that those applications would behave correctly. With YugabyteDB you found a blocker involving a reference to a partitioned table in the version under evaluation. Confirm the exact query before discussing its cause. These are historical evaluation findings.

The regional HA configuration you evaluated used nine nodes across three regions. Your accounts give roughly 64–72 cores and an estimated $250K; verify the quote, sizing and time period before using them. Edge resource limits were a separate concern. You projected reads and writes using anticipated hospital growth over five years and concluded that PostgreSQL had sufficient headroom. Durable RapidAI application data went to central managed RDS PostgreSQL with a standby. Components including Conductor and Orchestra used separate databases for their local or transient state; your notes describe self-hosting these on Kubernetes. Separating ownership helped avoid the cost of many managed instances and let individual components evolve. The platform has operated for roughly four years. Your reported revenue figure above $100M needs a period and attribution before use. Treat it as business context.

**Questions to rehearse**

1. Which customer requirement drove the choice? Which requirement was negotiable for V1?
2. How did you respond to the CTO’s suggestion, and who made the final call?
3. What workload did your test generate? Which result changed your recommendation?
4. Which compatibility issue did you reproduce, and which was a risk identified during evaluation?
5. What did the nine-node estimate buy, and which costs were included?
6. Where did writes go if the primary region failed? What recovery time and possible data loss did the business accept?
7. What evidence would make you revisit the decision today?

### 2. RapidAI — Conductor’s database bottleneck

Workflow execution generated more reads and writes than the original Conductor PostgreSQL instance handled comfortably. You traced the bottleneck to persistence and tuned shared buffers, working memory, WAL sizing and maintenance memory. Tuning bought headroom. The team eventually moved the hot path to Amazon ElastiCache, and you reported that it worked well afterward. The database separation in story 1 allowed this change without moving all application data. Specify which Conductor records moved, what remained durable and which changes you personally implemented.

**Questions to rehearse**

1. What symptom did operators see, and how did you distinguish a database bottleneck from a slow workflow worker?
2. Which measurement improved after tuning? What showed you had reached its limits?
3. What data could tolerate caching, and how did you recover after cache loss?
4. How did you roll out the change and establish that workflow delays improved?

### 3. RapidAI — Availability from hospital scanner to viewer

Hospitals needed to submit a study and see its result. The design had three parts: on-prem ingestion, cloud processing and the downstream RMA viewer. Multiple Kubernetes nodes at the hospital supported edge availability. Local processing offered a path during loss of internet connectivity when the local network and required resources remained available. In the cloud you prioritized receipt and processing of studies. A temporary configuration outage was more tolerable.

Regional health checks covered critical internal services and dependencies such as S3, EFS and RDS PostgreSQL. The path included AWS Global Accelerator, regional application load balancers, Kong and Kubernetes services. Replicas scaled from workload signals including queue depth, CPU and memory using KEDA. Node scaling used Cluster Autoscaler and later Karpenter. Describe exactly how load-balancer observations affected regional traffic in your deployment.

East and West used an S3 Multi-Region Access Point and cross-region replication. The viewer originally consumed from one region, which introduced replication delay when data landed elsewhere. You worked with the viewer team, and your latest account says both sides ultimately operated active-active. You recall a possible Lambda notification in the downstream path; verify the component if asked. A separate tradeoff you considered was a single active bucket with explicit switchover. Be ready to distinguish the topology at launch from later changes.

A stateful uploader needed all chunks of one file to reach the same pod. Client-IP affinity at Global Accelerator and a duration-based cookie at the ALB covered earlier hops. In your Kong configuration, hashing to a Kubernetes ClusterIP still allowed different pods to receive chunks. You diagnosed this and used a headless Service so Kong could select actual pod endpoints consistently. During a regional failure, on-prem orchestration waited and retried against the healthy region. This could delay a result.

**Questions to rehearse**

1. What did availability mean to a radiologist, and how did you measure it end to end?
2. Which dependency failures warranted moving traffic, and when could that make things worse?
3. How did you prove the broken affinity was on the last hop? What happened if the selected pod died?
4. Why choose Global Accelerator and MRAP? What did cross-region replication lag mean for the viewer?
5. What did you personally do to bring the viewer team into the availability design?
6. What happened if West processed a study but lost the acknowledgement before East retried?
7. Did you test a regional outage with an in-flight study? What recovery time did you observe, and which dependencies remained shared?

### 4. RapidAI — The first hospital’s firewall approvals

RapidAI was expanding beyond on-prem deployments so hospitals could process images locally or in the cloud. The platform used Spectro Cloud for edge Kubernetes management, RapidAI cloud services, metrics endpoints and registries for container images, including public sources. Each dependency had a rationale. The combined installation required roughly 20–30 outbound destinations. You knew approvals were required and underestimated their cumulative burden.

The first hospital and your services team spent weeks getting the deployment through network setup. The customer was unhappy. The team streamlined access with the management vendor and centralized dependencies so subsequent hospitals had a few destinations to approve. Later setups were smoother specifically on egress approvals. The tracing rollout gives you concrete evidence that you carried the lesson into a later design.

**Questions to rehearse**

1. What did you personally miss, and when did you acknowledge it to Services or the customer?
2. Which dependency did you personally change? Who handled the vendor and hospital coordination?
3. What did the hospital have to approve before and after the change?
4. How did you keep the first installation moving while redesigning the next one?
5. What would testing with outbound access denied by default have revealed?

### 5. RapidAI — Distributed tracing across edge and cloud

Escalations required engineers to piece together logs across a long-running clinical workflow. For some incidents, finding the failing step alone took about 30 minutes. You proposed tracing, obtained leadership support, defined success criteria and ran a proof of concept. You worked with vendors on OpenTelemetry interoperability, cost and compliance requirements. You built abstraction layers in multiple languages and instrumented services yourself. You worked with platform, RMA and RDV colleagues across US and India, shared the POC and gathered feedback. Your standards covered attributes, baggage, when to create spans, cardinality and span links versus parent-child relationships.

You report instrumenting most services in your repository and adding guidance in Claude settings and a PR check or comment to catch missing telemetry. Confirm precisely which part was automated. Some teams have adopted the conventions; others were still rolling out. Services staff can open an instrumented study trace and see where the workflow failed. The time estimate concerns locating the step, not the entire incident.

At hospitals, you replaced the former metrics agents with an OpenTelemetry agent and gateway, reusing the already approved cloud endpoint. The cloud routing layer kept metrics flowing to the Prometheus backend and forwarded traces to the selected vendor. Centralizing that route also reduced the effort of changing vendors. Identify the actual routing component if asked. You subsequently proposed combining logs, traces, edge diagnostics exposed through MCP, historical incidents and notifications for assisted triage. That proposal was still under discussion.

**Questions to rehearse**

1. Describe one escalation before tracing and how Services would investigate it afterward.
2. Why tracing? What decision did the POC allow leadership to make?
3. Which team gave you feedback, and what did you change because of it?
4. How did you control sensitive attributes, cardinality and vendor costs?
5. How did you validate that the on-prem rollout preserved existing metrics and firewall approvals?
6. How did you estimate the 30 minutes, and which workflows still lacked coverage?
7. What work did other engineers own after you introduced the abstractions?

### 6. RapidAI — Release process and configuration ownership

Scripts wrapping Helm helped ship the first cloud release. With customers live in several regions, upgrades took roughly four to six hours and engineers missed settings or image tags duplicated across locations. A deployment vendor was already being paid. Through supporting upgrades, you recognized that teams lacked a consistent way to request, produce and consume configuration. A DevOps team owned infrastructure; you took the initiative to design the release process.

You identified five sources: developer-defined settings such as service addresses and ports; immutable image tags from CI; SRE overrides such as affinity, requests, limits and log levels; Terraform outputs such as bucket names and database URLs; and secrets such as database credentials. Developers declared needs, infrastructure produced values under agreed names, and Helm consumed common and environment-specific values. For credentials, your notes describe a secret manager, External Secrets Operator and chart references. You designed the GitOps and infrastructure repository layouts, Argo CD provisioning and promotion of the same image tag across environments.

Your latest estimate is over 50% less deployment time and substantially fewer release incidents. Earlier notes mention an hour saved and an incident reduction above 80%. Verify scope, denominator and observation period before combining those figures.

**Questions to rehearse**

1. Why did you take this on while DevOps owned infrastructure? How did you agree on responsibilities?
2. Walk through one database credential from developer request to production deployment.
3. What failure would changing the deployment tool alone have left in place?
4. How did you migrate teams, handle overrides and roll back an incorrect change?
5. Were you measuring elapsed release time, engineer time, or both? How did you count incidents?

### 7. RapidAI — Releasing new models independently

The orchestration layer coordinated workflows lasting minutes to 30 minutes or more, on-prem and in the cloud. A study could require upload, de-identification, object storage, model selection using DICOM metadata, preparation of model inputs, inference and result dispatch. Across workflows, source delivery to the viewer could proceed while other steps determined which models to run. The platform supported both CPU and GPU workloads. Examples you gave include CTP, CTA and ICH.

The design goal was to avoid editing the common workflow whenever the model team shipped a model. You contributed to separating shared steps from model-specific sub-workflows. Packaging and registering the sub-workflow with a model deployment let the model team ship without waiting for a platform release. Confirm the registration mechanism you personally implemented. Stable hospital-specific version selection and the treatment of studies already accepted are good technical follow-ups.

**Questions to rehearse**

1. What steps did teams previously repeat to introduce a model?
2. Which steps stayed common, and what could a model author customize?
3. Who defined the interface and what feedback changed it?
4. How did registration, version pinning, retries and rollback work for in-flight studies?
5. Name a model release that proceeded independently. What coordination or waiting did that eliminate?

### 8. RapidAI — Navigator Pro and clinician-approved delivery

Earlier workflows sent generated results directly to the hospital’s PACS. You built the delivery architecture for the first radiology product, where a clinician reviewed a result and explicitly approved sending it back. The clinician could review in East while the hospital polled West. You kept result data in EFS/S3 and stored batch metadata and state in a shared database accessible to services in both regions.

The batch started in an initial state. Approval made it ready to send. The on-prem worker asked its regional service for work for that hospital. A database transaction locked an eligible batch and changed its state to claim it. The worker downloaded the result, delivered it to PACS and reported the outcome. An acknowledgement allowed the service to mark it sent. Failures and stuck transfers were tracked; a background reaper and bounded retries made eligible work available again. Row locking addressed competing claims. A lost downstream acknowledgement is a separate delivery question.

**Questions to rehearse**

1. What new clinical workflow did the approval step enable?
2. Why use a database-backed pull queue? How was a batch scoped to its hospital?
3. What prevented two workers from claiming the same batch? When did you release the row lock?
4. What if the metadata was visible before the result bytes reached the other region?
5. What if PACS accepted the result but the acknowledgement was lost?
6. How did the reaper distinguish slow work from abandoned work, and who handled exhausted retries?

### 9. RapidAI — Supporting hospitals while delivering Navigator Pro for RSNA

The new platform had ongoing escalations, sometimes across several hospital clusters at once. You estimate you spent roughly half your time on customer calls. Meanwhile, RSNA in November provided a fixed date to show Navigator Pro and the company’s expansion into radiology, models and third-party integrations. You needed uninterrupted design time while customers still needed help.

You trained other engineers to help on support calls, built debugging tools for the services team, designed the product and built it with other engineers. Support continued and the team demonstrated Navigator Pro at RSNA that year. The known milestone is the demonstration. Capture one actual tool, one responsibility another engineer assumed and any work you deferred.

**Questions to rehearse**

1. How did you decide which customer issue could wait and which needed you immediately?
2. What did you delegate, and how did you know the engineer was ready?
3. Which debugging tool saved Services a round trip to engineering?
4. What scope or competing work did you defer, and who agreed to it?
5. What was ready for the demonstration versus production afterward?

### 10. RapidAI — Hospital uploads stopped partway through

Some data arrived in the cloud, yet complete uploads or results went missing. The hospital initially suspected the cloud platform. Investigation with Services and the hospital traced intermittent failures to packets dropped by the hospital firewall. Keep this separate from initial endpoint allowlisting and the distinct issue referenced in your notes about IP-based versus DNS-based S3 allowlisting. The exact diagnostic evidence and remediation are still details to supply.

**Questions to rehearse**

1. What did an affected user see and how did you establish the impact?
2. How did you distinguish packet loss from an application retry or timeout problem?
3. What evidence persuaded the hospital network team to investigate?
4. What did you personally do during the escalation, and how did you verify complete uploads afterward?

### 11. RapidAI — Chunk uploads and short-lived tokens

Uploads began successfully, then later chunks received 401 responses. The token lifetime was about five minutes. Network speed looked sufficient. The configured hospital NTP server was down; the device clock had drifted, leaving too little effective token lifetime for a multipart upload. Your team added monitoring and alerting for NTP availability. Confirm the immediate recovery step, who issued the token, and how timestamps across edge and cloud demonstrated the drift.

**Questions to rehearse**

1. Why was the first successful chunk a useful clue?
2. What hypotheses did you rule out before checking time?
3. Which clocks and token timestamps did you compare?
4. What restored service immediately, and what would your new alert catch sooner?

### 12. RapidAI — Rook-Ceph on constrained edge clusters

Hospital clusters had limited resources; one example envelope you gave was eight CPUs and 16 GB of memory while storage and application workloads shared the environment. You saw storage management, configuration and persistence issues. You found an external vendor you referred to as Klyso, worked with it on several issues and reported that multi-node deployments stabilized. Use the resource numbers as an example environment. Verify vendor spelling and pick a specific persistence symptom before the interview.

**Questions to rehearse**

1. Which symptom or data-persistence failure did the hospital observe?
2. How did you separate resource pressure from configuration problems?
3. Why bring in a vendor, and which work did you personally own?
4. Which change resolved one concrete issue, and how did you test stability afterward?

### 13. RapidAI — Routing failures on a shared hospital host

Pods on a three-node on-prem Kubernetes cluster had trouble communicating. You observed missing DNAT entries and investigated contention from other workloads. A large hospital confirmed backups on its shared infrastructure. It allocated additional resources and moved the workload to another ESXi host, after which routing stabilized. Missing rules were observed; changing capacity and placement together limits what you can attribute to either change alone.

**Questions to rehearse**

1. What tests localized the issue to pod networking and missing rules?
2. Which measurements linked failures to backup activity?
3. How did you ask the customer to change infrastructure they owned?
4. How did you verify recovery, and what would you monitor on the next installation?

### 14. RapidAI — Regional upload failures and AWS Global Accelerator

Intermittent upload and download problems initially looked like a cloud-side issue. You compared affected customers with healthy customers and noticed a geographic cluster near Virginia. This narrowed the investigation to the Global Accelerator path. The team opened an AWS support case and asked AWS to inspect the relevant edge infrastructure. AWS confirmed a fault and repaired it. Uploads recovered. Your geographic observation and escalation are the clearest personal contributions. Capture what you communicated to customers while root cause was uncertain.

**Questions to rehearse**

1. Who coordinated the incident, and which decisions were yours?
2. What evidence distinguished a regional traffic-path issue from a hospital firewall or application fault?
3. What did you give AWS to help it reproduce or locate the problem?
4. Was there a workaround? What did Services tell affected hospitals before AWS confirmed the fault?
5. How did you verify customer recovery and close the incident?

### 15. Upload/download architecture — Disagreeing over Xtension versus S3

You favored building the upload/download path on S3. Management selected Xtension for business reasons. You then worked directly with the Xtension team on the chosen path. Your earlier notes flagged company attribution, the business rationale, the implementation detail and the outcome for confirmation. This is evidence of commitment after a decision. A peer changing your technical judgment would need its own supporting facts.

**Questions to rehearse**

1. Which concrete issue did your S3 proposal solve, and what tradeoff did you present fairly?
2. Why did the business prefer Xtension? What context did the decision-maker have?
3. How did you voice disagreement and signal commitment once the decision was made?
4. What did you deliver with the Xtension team, and what improved for customers?
5. Did you eventually change your view, or did you execute a decision you still saw differently?

### 16. ZEDEDA — Building IAM for an edge control plane

ZEDEDA managed customers’ edge devices, their applications and their lifecycle. EVE (Edge Virtualization Engine) ran on devices; ZedCloud was the cloud control plane. You spent time on EVE and most of your tenure on the cloud team, learning from senior engineers and contributing broadly. Your rough estimate of contributing over 30% of cloud code is hard to substantiate; the components below describe ownership more concretely.

You built IAM and authentication services. Enterprises contained projects; roles, scopes and users controlled operations on resources. Role definitions, scope assignments and users lived in persistent storage. Early authentication used tokens tracked in Redis, including validation and expiry. The system later moved to JWTs. Distinguish user identity from enrollment of a physical device.

**Questions to rehearse**

1. Which IAM decisions did you make yourself, and where did senior engineers guide the design?
2. Give one example of a role whose scope was limited to a project.
3. Why did you initially track tokens in Redis? How did expiry and revocation work?
4. What motivated moving to JWTs, and what changed operationally?

### 17. ZEDEDA — Device enrollment, signed payloads and protected secrets

Customers created an enterprise/project and registered devices. You described certificate-based and serial-number enrollment paths. An EVE image could carry bootstrap material; on first boot the device identified itself and presented its device identity, with TPM-backed key generation on supported hardware. The cloud validated the enrollment information, associated the device identity with the registered device, and used that identity for subsequent communication. Describe the actual proof-of-possession check, what was installed in the image and the rotation policy only to the extent you can verify them.

Devices polled outward through firewalls. TLS protected transport. Application-level signatures verified payload integrity and authenticity in both directions. A sender signed with its private key and a receiver checked the public key. You recalled separate credentials for onboarding, identity, signing and encryption; verify the exact division before enumerating them. At rest, a service sent secrets to HashiCorp Vault for AES-based encryption, stored ciphertext in the database, and requested decryption when building authorized configuration.

A network password or similar embedded configuration secret received separate payload encryption for the intended device, including when traffic passed through a TLS-terminating intermediary. You learned and implemented the ECDH-based key-agreement path with senior engineers. Each endpoint used its private key and the other endpoint’s public key to derive shared material for symmetric encryption. Verify whether the keys were ephemeral before using the term ECDHE. Explain separately who designed the protocol and which integration you implemented.

**Questions to rehearse**

1. How did you bootstrap trust for a previously unseen device? What did the serial number establish?
2. Where did private keys live and how did a device prove it controlled one?
3. What different problems did TLS, signatures, Vault and field-level encryption solve?
4. Which plaintext existed where during configuration assembly, and who could request decryption?
5. What did a senior colleague teach you, and what part did you personally implement?
6. How did you rotate or revoke credentials for a device that could be offline?

### 18. ZEDEDA — Building and distributing desired configuration

An operator used APIs to specify networks, storage, app instances, source URLs and credentials. Domain services validated and persisted the requests and sent Kafka notifications about changes. A configuration builder gathered relevant state from participating services, assembled a device configuration, calculated a hash and persisted it. This design let a device behind a firewall initiate the connection itself.

On a poll, the device sent its last configuration hash. The service could respond with an unchanged response (you recall HTTP 304) or return updated configuration. A later poll carried the new hash. Clarify what was tracked as sent, received and successfully applied. A device reporting a hash establishes only what the protocol specifies. This example also explains the relationships that motivated the PostgreSQL migration.

**Questions to rehearse**

1. Walk through an operator changing the network used by one application.
2. How did the builder avoid publishing an inconsistent combination of related changes?
3. How did polling behave after long disconnection or duplicate Kafka delivery?
4. How did you tell whether a device had received a configuration and whether it had successfully applied it?

### 19. ZEDEDA — Device status, telemetry and reconnect bursts

Factory devices could disconnect for days and reconnect with accumulated data. Info and metrics reports also acted as heartbeats. Updating a relational row on every ping created write pressure as the fleet grew and affected the wider platform. You took the lead on moving last-seen updates into Redis. A change in device state generated a Kafka event, and a consumer updated persistent status. A steady stream of healthy pings therefore produced far fewer relational writes.

Your account names both InfluxDB and TimescaleDB for time-series data; confirm whether these were different phases or paths. Logs and telemetry were separated from configuration traffic. A dedicated gateway validated devices and signatures and forwarded logs to Elasticsearch for visualization. The reported result was reduced database stress and more stable operation. Confirm the scale in devices versus customers and any before/after measurement rather than relying on a rough recollection.

**Questions to rehearse**

1. Why was every heartbeat originally persisted, and what behavior had to stay the same?
2. How did you distinguish a missed heartbeat from a confirmed outage?
3. How did a Redis restart or an out-of-order Kafka event affect the durable status?
4. What happened when many devices reconnected together?
5. Which database signal improved? Why separate log ingestion from configuration?

### 20. ZEDEDA — Cassandra to PostgreSQL migration

Cassandra was already in use when you joined after college. You were later assigned the evaluation of its replacement. Large customers had dedicated deployments and smaller customers shared a SaaS deployment. You measured read/write needs per deployment and projected five years of growth. Device, network, storage and app-instance records were closely related. New product features introduced new queries; joins, foreign keys and transactional changes suited the workload. You recommended PostgreSQL.

Roughly 25 services were affected. An existing abstraction layer helped, but a relational design required reworking schemas, indexes, joins, relationships and service access. You built the migration adapter/script to read Cassandra data, transform it into the new model and load PostgreSQL. Engineers worked with you. You rehearsed the automated process multiple times using production Cassandra backups, including the day before cutover. You checked quantities and content against expected transformations and verified operations on migrated data.

A maintenance window was acceptable at that stage. On cutover day the team stopped incoming traffic, drained Kafka, migrated, validated and routed traffic to the new cluster. The old cluster and application version remained available. Rollback was straightforward before PostgreSQL accepted new writes; afterward, an unchanged old cluster could miss acknowledged updates. The cutover succeeded. Earlier notes refer to a 3× performance improvement; confirm the metric, test and baseline before citing it.

With tighter downtime requirements today, you would backfill historical data and keep the fallback current while moving traffic in stages. Your proposed dual-write approach needs an answer for partial success, ordering and validation. In discussion we identified one authoritative writer and durable replay/reconciliation as a way to address that. This is a retrospective design, separate from the maintenance-window migration you executed.

**Questions to rehearse**

1. Who chose Cassandra originally, and what work did you personally own later?
2. What real query or transaction was awkward? Why was remodeling Cassandra insufficient?
3. Why size per deployment? Which five-year assumptions mattered most?
4. How did you coordinate changes across roughly 25 services and divide ownership among engineers?
5. What did a rehearsal catch, and how did validation account for different schemas?
6. How did you know Kafka had drained and database writes had completed?
7. What was the last safe rollback point, and what would you change today?
8. Why was a maintenance window the right business decision then?

### 21. Backpressure — Preventing a downstream database slowdown from spreading

Your written notes describe consumers whose slow database operations caused more in-flight work, connection-pool exhaustion, rising latency and request errors. You limited concurrency and paused consumption when in-flight work or queue depth crossed a threshold. Kafka buffered accepted work. If broker capacity also came under pressure, the gateway rejected incoming work to protect the wider system. Confirm the employer and project before attributing this to ZEDEDA, plus the observable outcome and how thresholds were chosen.

**Questions to rehearse**

1. What first indicated database saturation rather than insufficient consumers?
2. Where did you apply backpressure and how did consumption resume?
3. How much backlog could Kafka absorb before retention, disk or deadline limits mattered?
4. Which requests were shed, what did clients experience, and what improved after rollout?

### 22. Growing engineers — Choose one interaction

Engineers worked with you on the ZEDEDA migration and on RapidAI distributed tracing. During the Navigator Pro deadline you trained engineers to help with customer support and gave debugging tools to Services. Those are three settings you can use. Pick the one where you can recall an individual’s initial challenge, your feedback, the ownership you handed over, and what they subsequently did on their own. The RSNA delivery is a team outcome; individual growth needs its own observation.

**Questions to rehearse**

1. What could the engineer already do, and what did they want to learn?
2. Describe one call, migration task or instrumentation change you coached them through.
3. What feedback did you give, and how did you adapt if it did not land?
4. When did you step back? What did the engineer later handle independently?
5. What did you learn from them or change in your mentoring approach?

### Final rehearsal

Rehearse one specific coaching interaction and its outcome, one decision a peer persuaded you to change, and one concrete thing you delivered after the Xtension decision. For every story, distinguish your actions from the team’s and use numbers you can explain.

I joined RapidAI to help build its edge-cloud platform from the ground up. I got to see that work through several stages: building the first version, onboarding hospitals, and scaling it in production. One thing I’m particularly proud of is that model teams can now release a new model without waiting for a platform upgrade. We also used the same platform to build Navigator Pro.

For my next role, I want to go deeper into cloud infrastructure. Across RapidAI and ZEDEDA, the work I’ve enjoyed most has been orchestration, reliability, and managing distributed systems. That’s what draws me to Lambda’s GPU control-plane team. It builds on experience I already have and gives me a new challenge in managing GPU infrastructure at scale.
