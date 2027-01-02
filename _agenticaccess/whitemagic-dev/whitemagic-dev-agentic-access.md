---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 10
api_specs:
- filename: whitemagic-dev-aer1-api-openapi.yml
  format: yaml
  label: WhiteMagic Aer1 API
  slug: whitemagic-dev-aer1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-aer1-api-openapi.yml
- filename: whitemagic-dev-anchors-api-openapi.yml
  format: yaml
  label: WhiteMagic Anchors API
  slug: whitemagic-dev-anchors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-anchors-api-openapi.yml
- filename: whitemagic-dev-confinement-api-openapi.yml
  format: yaml
  label: WhiteMagic Confinement API
  slug: whitemagic-dev-confinement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-confinement-api-openapi.yml
- filename: whitemagic-dev-conformance-api-openapi.yml
  format: yaml
  label: WhiteMagic Conformance API
  slug: whitemagic-dev-conformance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-conformance-api-openapi.yml
- filename: whitemagic-dev-crystals-api-openapi.yml
  format: yaml
  label: WhiteMagic Crystals API
  slug: whitemagic-dev-crystals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-crystals-api-openapi.yml
- filename: whitemagic-dev-erc8004-api-openapi.yml
  format: yaml
  label: WhiteMagic Erc8004 API
  slug: whitemagic-dev-erc8004-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-erc8004-api-openapi.yml
- filename: whitemagic-dev-health-api-openapi.yml
  format: yaml
  label: WhiteMagic Health API
  slug: whitemagic-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-health-api-openapi.yml
- filename: whitemagic-dev-info-api-openapi.yml
  format: yaml
  label: WhiteMagic Info API
  slug: whitemagic-dev-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-info-api-openapi.yml
- filename: whitemagic-dev-mcp-api-openapi.yml
  format: yaml
  label: WhiteMagic MCP API
  slug: whitemagic-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-mcp-api-openapi.yml
- filename: whitemagic-dev-notarize-api-openapi.yml
  format: yaml
  label: WhiteMagic Notarize API
  slug: whitemagic-dev-notarize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-notarize-api-openapi.yml
- filename: whitemagic-dev-receipts-api-openapi.yml
  format: yaml
  label: WhiteMagic Receipts API
  slug: whitemagic-dev-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-receipts-api-openapi.yml
- filename: whitemagic-dev-revocations-api-openapi.yml
  format: yaml
  label: WhiteMagic Revocations API
  slug: whitemagic-dev-revocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-revocations-api-openapi.yml
- filename: whitemagic-dev-verify-anchor-api-openapi.yml
  format: yaml
  label: WhiteMagic Verify Anchor API
  slug: whitemagic-dev-verify-anchor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-verify-anchor-api-openapi.yml
- filename: whitemagic-dev-verify-api-openapi.yml
  format: yaml
  label: WhiteMagic Verify API
  slug: whitemagic-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-verify-api-openapi.yml
- filename: whitemagic-dev-verify-confinement-api-openapi.yml
  format: yaml
  label: WhiteMagic Verify Confinement API
  slug: whitemagic-dev-verify-confinement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-verify-confinement-api-openapi.yml
- filename: whitemagic-dev-verify-receipt-api-openapi.yml
  format: yaml
  label: WhiteMagic Verify Receipt API
  slug: whitemagic-dev-verify-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whitemagic-dev/openapi/whitemagic-dev-verify-receipt-api-openapi.yml
consequence_counts:
  read: 10
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WhiteMagic Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'WhiteMagic exposes 23 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WhiteMagic
provider_slug: whitemagic-dev
slug: whitemagic-dev-agentic-access
source_filename: whitemagic-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/whitemagic-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 10\n    acting: 13\n  by_consequence:\n    read: 10\n    write: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info\n  method: get\n  operationId: info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify\n  method: post\n  operationId: verify\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify-receipt\n  method: post\n  operationId: verifyReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify-confinement\n  method: post\n  operationId: verifyConfinement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /confinement/verify\n  method:\
  \ post\n  operationId: verifyConfinementAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify-anchor\n  method: post\n  operationId: verifyAnchor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /aer1/verify\n  method: post\n  operationId: verifyAer1Receipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /anchors\n  method: post\n  operationId: storeAnchor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /anchors/{digest}\n  method: get\n  operationId: getAnchor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /revocations/{issuer}\n  method: get\n  operationId: getRevocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conformance\n  method: post\n  operationId: conformance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crystals\n  method: post\n  operationId: storeCrystal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crystals/{id}\n  method: get\n  operationId: getCrystal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /crystals/{id}\n  method: delete\n  operationId: deleteCrystal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crystals/erasures\n  method: get\n  operationId: getCrystalErasures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crystals/lineage\n  method: get\n  operationId: getCrystalLineage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crystals/owner-locator\n  method: get\n  operationId: crystalOwnerLocator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /notarize\n  method: post\n  operationId: notarize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notarize/{digest}\n  method: get\n  operationId: getNotarization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receipts/{tx}\n  method: get\n  operationId: getReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erc8004/validate\n  method: post\n  operationId: erc8004Validate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/whitemagic-dev/agentic-access/whitemagic-dev-agentic-access.yml
summary_line: 23 operations · 13 acting
tags:
- Company
- Artificial Intelligence
- Memory
- Local
- Continuity
---
