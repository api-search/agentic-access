---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 14
api_specs:
- filename: ffraud-com-account-api-openapi.yml
  format: yaml
  label: FFraud Account API
  slug: ffraud-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-account-api-openapi.yml
- filename: ffraud-com-community-api-openapi.yml
  format: yaml
  label: FFraud Community API
  slug: ffraud-com-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-community-api-openapi.yml
- filename: ffraud-com-compatibility-api-openapi.yml
  format: yaml
  label: FFraud Compatibility API
  slug: ffraud-com-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-compatibility-api-openapi.yml
- filename: ffraud-com-device-api-openapi.yml
  format: yaml
  label: FFraud Device API
  slug: ffraud-com-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-device-api-openapi.yml
- filename: ffraud-com-domain-api-openapi.yml
  format: yaml
  label: FFraud Domain API
  slug: ffraud-com-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-domain-api-openapi.yml
- filename: ffraud-com-email-api-openapi.yml
  format: yaml
  label: FFraud Email API
  slug: ffraud-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-email-api-openapi.yml
- filename: ffraud-com-ip-api-openapi.yml
  format: yaml
  label: FFraud IP API
  slug: ffraud-com-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-ip-api-openapi.yml
- filename: ffraud-com-system-api-openapi.yml
  format: yaml
  label: FFraud System API
  slug: ffraud-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-system-api-openapi.yml
consequence_counts:
  read: 14
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FFraud Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'FFraud exposes 25 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FFraud
provider_slug: ffraud-com
slug: ffraud-com-agentic-access
source_filename: ffraud-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/ffraud-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 14\n    acting: 11\n  by_consequence:\n    read: 14\n    write: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /public/ip/{ip}\n  method: get\n  operationId: publicIpCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ip/check\n  method: post\n  operationId: ipCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ip/batch\n  method: post\n  operationId: ipBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/email/check\n  method: post\n  operationId: publicEmailCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/check\n  method: post\n  operationId: emailCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/batch\n  method: post\n  operationId: emailBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/report\n  method: post\n  operationId: emailReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/lists\n  method: get\n  operationId: emailListsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/email/lists/{domain}\n  method: put\n  operationId: emailListsPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/lists/{domain}\n  method: delete\n  operationId: emailListsDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/domain/{domain}\n  method: get\n  operationId: publicDomainReputation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/ip/{ip}/report\n\
  \  method: post\n  operationId: reportIp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/ip/{ip}/reports\n  method: get\n  operationId: listReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/ip/{ip}/reports/{report_id}/vote\n  method: post\n  operationId: voteReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/reporters/leaderboard\n  method: get\n  operationId: reportersLeaderboard\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/reporters/stats\n  method: get\n  operationId: reportersStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/report/bulk\n  method: post\n  operationId: bulkReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: deviceEvents\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{id}\n  method: get\n  operationId: deviceEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compat/abuseipdb/v2/check\n  method: get\n  operationId: compatAbuseipdbCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compat/ipqs/json/{key}/{ip}\n  method: get\n  operationId: compatIpqsCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /compat/ipinfo/{ip}\n  method: get\n  operationId: compatIpinfoCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ffraud-com/agentic-access/ffraud-com-agentic-access.yml
summary_line: 25 operations · 11 acting
tags:
- Fraud Prevention
- IP Lookup
- Email Verification
- Device Fingerprinting
- Open Data
---
