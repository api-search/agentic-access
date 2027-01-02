---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 17
api_specs:
- filename: makemark-io-billing-api-openapi.yml
  format: yaml
  label: Mark Billing API
  slug: makemark-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-billing-api-openapi.yml
- filename: makemark-io-capture-api-openapi.yml
  format: yaml
  label: Mark Capture API
  slug: makemark-io-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-capture-api-openapi.yml
- filename: makemark-io-checkout-api-openapi.yml
  format: yaml
  label: Mark Checkout API
  slug: makemark-io-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-checkout-api-openapi.yml
- filename: makemark-io-details-api-openapi.yml
  format: yaml
  label: Mark Details API
  slug: makemark-io-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-details-api-openapi.yml
- filename: makemark-io-events-api-openapi.yml
  format: yaml
  label: Mark Events API
  slug: makemark-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-events-api-openapi.yml
- filename: makemark-io-identities-api-openapi.yml
  format: yaml
  label: Mark Identities API
  slug: makemark-io-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-identities-api-openapi.yml
- filename: makemark-io-keys-api-openapi.yml
  format: yaml
  label: Mark Keys API
  slug: makemark-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-keys-api-openapi.yml
- filename: makemark-io-libraries-api-openapi.yml
  format: yaml
  label: Mark Libraries API
  slug: makemark-io-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-libraries-api-openapi.yml
- filename: makemark-io-offers-api-openapi.yml
  format: yaml
  label: Mark Offers API
  slug: makemark-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-offers-api-openapi.yml
- filename: makemark-io-orgs-api-openapi.yml
  format: yaml
  label: Mark Orgs API
  slug: makemark-io-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-orgs-api-openapi.yml
- filename: makemark-io-proof-api-openapi.yml
  format: yaml
  label: Mark Proof API
  slug: makemark-io-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-proof-api-openapi.yml
- filename: makemark-io-proofs-api-openapi.yml
  format: yaml
  label: Mark Proofs API
  slug: makemark-io-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-proofs-api-openapi.yml
- filename: makemark-io-releases-api-openapi.yml
  format: yaml
  label: Mark Releases API
  slug: makemark-io-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-releases-api-openapi.yml
- filename: makemark-io-search-api-openapi.yml
  format: yaml
  label: Mark Search API
  slug: makemark-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-search-api-openapi.yml
- filename: makemark-io-verify-api-openapi.yml
  format: yaml
  label: Mark Verify API
  slug: makemark-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-verify-api-openapi.yml
consequence_counts:
  physical: 1
  read: 17
  safety-critical: 2
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Mark Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /proof/revoke-batch
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /proof/{id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout
operation_count: 38
overview: 'Mark exposes 38 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 18 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mark
provider_slug: makemark-io
slug: makemark-io-agentic-access
source_filename: makemark-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/makemark-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    acting: 21\n    connected: 17\n  by_consequence:\n    write: 18\n    read: 17\n    safety-critical: 2\n    physical: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /keys\n  method: post\n  operationId: createFreeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys/wallet/challenge\n  method: post\n  operationId: createWalletChallenge\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys/wallet\n  method: post\n  operationId: createWalletKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proof\n  method: post\n  operationId: stampContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proof/batch\n  method: post\n\
  \  operationId: stampBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify\n  method: post\n  operationId: verifyContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proof/{id}\n  method: get\n  operationId: getProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proof/{id}/bundle\n  method: get\n  operationId: getBundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proof/{id}/validity\n  method: post\n  operationId: setValidity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proof/{id}/details\n  method: delete\n  operationId: removeDocumentDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /details/{lookup}\n  method: get\n  operationId: getDocumentByLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /proof/{id}/text\n  method: post\n  operationId: addPublicText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proof/{id}/quote\n  method: post\n  operationId: checkQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proof/{id}/exports\n  method: post\n  operationId: registerStampedCopy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /proof/{id}/visibility\n  method: patch\n  operationId: setVisibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proofs\n  method: get\n  operationId: listProofs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proof/{id}/revoke\n  method: post\n  operationId: revokeProof\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\
  - path: /proof/{id}/statement\n  method: post\n  operationId: correctStatement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout\n  method: post\n  operationId: buyStamps\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search\n  method: get\n  operationId:\
  \ searchRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offers\n  method: get\n  operationId: listOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capture/lookup\n  method: get\n  operationId: lookupPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /identities\n  method: post\n  operationId: createIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /identities\n  method: get\n  operationId: listIdentities\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /identities/{id}/verify\n  method: post\n  operationId: verifyIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /identities/{value}/proofs\n  method: get\n  operationId: listPublisherRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /identities/{domain}/keys.json\n  method: get\n  operationId: getCompanyKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /libraries\n  method: post\n  operationId:\
  \ createLibrary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /releases/preview\n  method: post\n  operationId: previewRelease\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /releases\n  method: post\n  operationId: createRelease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{domain}/register\n  method: get\n  operationId: getOrgRegister\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{domain}/records/{codeOrId}\n  method: get\n  operationId: getOrgRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{domain}/check\n  method: post\n  operationId: checkOrgCopy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{domain}/feed.json\n  method: get\n  operationId: getOrgFeedJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{domain}/feed.xml\n  method: get\n  operationId: getOrgFeedAtom\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proof/revoke-batch\n  method: post\n  operationId: revokeBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/makemark-io/agentic-access/makemark-io-agentic-access.yml
summary_line: 38 operations · 21 acting · 2 human-in-the-loop
tags:
- Company
- Content Authenticity
- Timestamping
- Digital Signature
- Provenance
- Verification
- MCP
- AI Agents
---
