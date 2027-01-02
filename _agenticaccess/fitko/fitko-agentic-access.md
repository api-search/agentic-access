---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 20
api_specs:
- filename: fitko-routing-api-openapi.yml
  format: yaml
  label: FIT-Connect Routing API
  slug: fit-connect-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-routing-api-openapi.yml
- filename: fitko-antwort-empfangen-api-openapi.yml
  format: yaml
  label: FITKO Antwort empfangen API
  slug: fitko-antwort-empfangen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-antwort-empfangen-api-openapi.yml
- filename: fitko-antwort-senden-api-openapi.yml
  format: yaml
  label: FITKO Antwort senden API
  slug: fitko-antwort-senden-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-antwort-senden-api-openapi.yml
- filename: fitko-area-api-openapi.yml
  format: yaml
  label: FITKO Area API
  slug: fitko-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-area-api-openapi.yml
- filename: fitko-einreichungs-bermittlung-api-openapi.yml
  format: yaml
  label: FITKO Einreichungsübermittlung API
  slug: fitko-einreichungs-bermittlung-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-einreichungs-bermittlung-api-openapi.yml
- filename: fitko-einreichungsempfang-api-openapi.yml
  format: yaml
  label: FITKO Einreichungsempfang API
  slug: fitko-einreichungsempfang-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-einreichungsempfang-api-openapi.yml
- filename: fitko-fachlich-api-openapi.yml
  format: yaml
  label: FITKO Fachlich API
  slug: fitko-fachlich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-fachlich-api-openapi.yml
- filename: fitko-search-api-openapi.yml
  format: yaml
  label: FITKO Search API
  slug: fitko-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-search-api-openapi.yml
- filename: fitko-technisch-api-openapi.yml
  format: yaml
  label: FITKO Technisch API
  slug: fitko-technisch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-technisch-api-openapi.yml
- filename: fitko-vorgangsverwaltung-api-openapi.yml
  format: yaml
  label: FITKO Vorgangsverwaltung API
  slug: fitko-vorgangsverwaltung-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-vorgangsverwaltung-api-openapi.yml
- filename: fitko-webhooks-api-openapi.yml
  format: yaml
  label: FITKO Webhooks API
  slug: fitko-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 20
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FITKO Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/cases/{caseId}/events
operation_count: 30
overview: 'FITKO exposes 30 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FITKO
provider_slug: fitko
slug: fitko-agentic-access
source_filename: fitko-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/fitko-routing-api-openapi.yml, openapi/fitko-submission-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 20\n    acting: 10\n  by_consequence:\n    read: 20\n    physical: 1\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /routes\n  method: get\n  operationId: route\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /areas\n  method: get\n  operationId: area\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /info\n  method: get\n  operationId: get-info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/destinations/{destinationId}\n  method: get\n  operationId: get-destination-info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/destinations/{destinationId}/keys/{keyId}\n  method: get\n  operationId: get-destination-key\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/limits/{fromDestinationId}/{toDestinationId}\n  method: get\n  operationId: get-destination-limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/search-destinations/by-process-message\n  method:\
  \ get\n  operationId: search-destinations-by-process-message\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/cases/{caseId}/events\n  method: get\n  operationId: get-case-events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/read-all-event-logs\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n    - https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/cases/{caseId}/events\n  method: post\n  operationId: send-case-event\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/cases/{caseId}\n  method: get\n  operationId: get-case\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n    - https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/cases\n  method: get\n  operationId: get-cases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n    - https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/cases\n  method: post\n  operationId: post-case\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/replies\n  method: get\n  operationId: get-replies-for-pickup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/replies\n  method: post\n  operationId: create-reply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/replies/{replyId}\n  method: get\n  operationId: get-reply\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/replies/{replyId}\n  method: put\n  operationId: submit-reply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/replies/{replyId}/accept\n  method: put\n  operationId: put-reply-accept\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/replies/{replyId}/reject\n  method: put\n  operationId: put-reply-reject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/replies/{replyId}/attachments/{attachmentId}\n  method: get\n  operationId: get-reply-attachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/replies/{replyId}/attachments/{attachmentId}\n  method: put\n  operationId: add-reply-attachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/replies/{replyId}/events\n  method: get\n  operationId: get-reply-events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/manage-destinations\n    - https://schema.fitko.de/fit-connect/oauth/scopes/read-all-event-logs\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n    - https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/submissions\n  method: get\n  operationId: get-submissions-for-pickup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/submissions\n  method: post\n  operationId: create-submission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/submissions/{submissionId}\n  method: get\n  operationId: get-submission\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/submissions/{submissionId}\n  method: put\n  operationId: submit-submission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/submissions/{submissionId}/attachments/{attachmentId}\n  method: get\n  operationId: get-submission-attachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/submissions/{submissionId}/attachments/{attachmentId}\n\
  \  method: put\n  operationId: add-submission-attachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/submissions/{submissionId}/events\n  method: get\n  operationId: get-submission-events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://schema.fitko.de/fit-connect/oauth/scopes/manage-destinations\n    - https://schema.fitko.de/fit-connect/oauth/scopes/read-all-event-logs\n    - https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n    - https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/info\n\
  \  method: get\n  operationId: get-info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/jwks.json\n  method: get\n  operationId: get-jwks.json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fitko/agentic-access/fitko-agentic-access.yml
summary_line: 30 operations · 10 acting
tags:
- Company
- Government
- Public Sector
- E-Government
- Germany
- Digital Administration
- Interoperability
---
