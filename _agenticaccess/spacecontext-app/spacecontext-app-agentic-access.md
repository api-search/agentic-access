---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 17
api_specs:
- filename: spacecontext-app-agent-api-openapi.yml
  format: yaml
  label: Space Context Agent API
  slug: spacecontext-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-agent-api-openapi.yml
- filename: spacecontext-app-auth-api-openapi.yml
  format: yaml
  label: Space Context Auth API
  slug: spacecontext-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-auth-api-openapi.yml
- filename: spacecontext-app-capture-profiles-api-openapi.yml
  format: yaml
  label: Space Context Capture Profiles API
  slug: spacecontext-app-capture-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-capture-profiles-api-openapi.yml
- filename: spacecontext-app-frames-api-openapi.yml
  format: yaml
  label: Space Context Frames API
  slug: spacecontext-app-frames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-frames-api-openapi.yml
- filename: spacecontext-app-me-api-openapi.yml
  format: yaml
  label: Space Context Me API
  slug: spacecontext-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-me-api-openapi.yml
- filename: spacecontext-app-media-api-openapi.yml
  format: yaml
  label: Space Context Media API
  slug: spacecontext-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-media-api-openapi.yml
- filename: spacecontext-app-openapi-json-api-openapi.yml
  format: yaml
  label: Space Context Openapi.json API
  slug: spacecontext-app-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-openapi-json-api-openapi.yml
- filename: spacecontext-app-scans-api-openapi.yml
  format: yaml
  label: Space Context Scans API
  slug: spacecontext-app-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-scans-api-openapi.yml
- filename: spacecontext-app-search-api-openapi.yml
  format: yaml
  label: Space Context Search API
  slug: spacecontext-app-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-search-api-openapi.yml
- filename: spacecontext-app-space-context-api-api-openapi.yml
  format: yaml
  label: Space Context Space Context API
  slug: spacecontext-app-space-context-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-space-context-api-api-openapi.yml
- filename: spacecontext-app-spaces-api-openapi.yml
  format: yaml
  label: Space Context Spaces API
  slug: spacecontext-app-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-spaces-api-openapi.yml
- filename: spacecontext-app-wallet-api-openapi.yml
  format: yaml
  label: Space Context Wallet API
  slug: spacecontext-app-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-wallet-api-openapi.yml
consequence_counts:
  physical: 1
  read: 17
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Space Context Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /scans/{id}/start
operation_count: 29
overview: 'Space Context exposes 29 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 11 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Space Context
provider_slug: spacecontext-app
slug: spacecontext-app-agentic-access
source_filename: spacecontext-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/spacecontext-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 17\n    acting: 12\n  by_consequence:\n    read: 17\n    write: 11\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getApiInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n\
  \  operationId: getCurrentKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{key}\n  method: get\n  operationId: getEvidenceFrame\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces\n  method: get\n  operationId: listSpaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces\n  method: post\n  operationId: createSpace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spaces/{id}\n  method: get\n  operationId: getSpace\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces/{id}\n  method: delete\n  operationId: deleteSpace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spaces/{id}/scans\n  method: get\n  operationId: listSpaceScans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces/{id}/scans\n  method: post\n  operationId: createScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /spaces/{id}/scans/{scan_id}\n  method: get\n  operationId: getSpaceScan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces/{id}/skill\n  method: get\n  operationId: getSpaceSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces/{id}/markdown\n  method: get\n  operationId: getSpaceMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spaces/{id}/ask\n  method: post\n  operationId: askSpace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spaces/{id}/diff\n  method: get\n  operationId: getSpaceDiff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchSpaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallet\n  method: get\n  operationId: getWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans/{id}\n  method: get\n  operationId: getScan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans/{id}\n  method: delete\n  operationId: cancelScan\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scans/{id}/events\n  method: get\n  operationId: streamScanEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans/{id}/frames/{index}\n  method: put\n  operationId: uploadScanFrame\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scans/{id}/video\n  method: put\n  operationId: uploadScanVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scans/{id}/start\n  method: post\n  operationId: startScan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /frames/check\n  method: post\n  operationId: checkFrame\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /capture-profiles\n  method: get\n  operationId: listCaptureProfiles\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capture-profiles/{space_type}\n  method: get\n  operationId: getCaptureProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/device\n  method: post\n  operationId: startDeviceSignIn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/device/token\n  method: post\n  operationId: claimDeviceSignIn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/credits\n  method: post\n  operationId: buyAgentCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/spacecontext-app/agentic-access/spacecontext-app-agentic-access.yml
summary_line: 29 operations · 12 acting
tags:
- Home Inventory
- Real Estate
- Insurance
- AI Agents
- Facilities
---
