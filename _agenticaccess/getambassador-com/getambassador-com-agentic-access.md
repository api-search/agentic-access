---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 16
api_specs:
- filename: getambassador-com-json-api-openapi.yml
  format: yaml
  label: Ambassador JSON API
  slug: getambassador-com-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getambassador-com/openapi/getambassador-com-json-api-openapi.yml
- filename: getambassador-com-oauth-api-openapi.yml
  format: yaml
  label: Ambassador OAuth API
  slug: getambassador-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getambassador-com/openapi/getambassador-com-oauth-api-openapi.yml
consequence_counts:
  physical: 4
  read: 16
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ambassador Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /{username}/{token}/json/order/add/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /{username}/{token}/json/order/record/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /{username}/{token}/json/order/update/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /{username}/{token}/json/orders/bulk/{chain_id}/finalize/
operation_count: 31
overview: 'Ambassador exposes 31 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 11 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ambassador
provider_slug: getambassador-com
slug: getambassador-com-agentic-access
source_filename: getambassador-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/getambassador-com-v3-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    acting: 15\n    connected: 16\n  by_consequence:\n    write: 11\n    read: 16\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /oauth/token\n  method: post\n  operationId: oauth_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{username}/{token}/json/ambassador/all/\n  method: get\n  operationId: ambassadorall\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/ambassador/get/\n  method: get\n  operationId: ambassadorget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/ambassador/stats/\n  method: get\n  operationId: ambassadorstats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/ambassador/update\n  method: post\n  operationId: ambassadorupdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /{username}/{token}/json/company/token/\n  method: get\n  operationId: companytoken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/compliance/export/\n  method: post\n  operationId: complianceexport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{username}/{token}/json/compliance/remove/\n  method: post\n  operationId: complianceremove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /{username}/{token}/json/contact_journey/all/\n  method: get\n  operationId: get_{username}{password}jsonjourneyall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/contact_journey/get/\n  method: post\n  operationId: get_{username}{password}jsonjourneyget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{username}/{token}/json/contact_journey/start/\n  method: post\n  operationId: get_{username}{password}jsonjourneystart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{username}/{token}/json/contact_journey/transition/\n  method: post\n  operationId: get_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/group/all/\n  method: get\n  operationId: groupall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/group/get/\n  method: post\n  operationId: groupget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{username}/{token}/json/journey/add/\n  method: post\n  operationId: get_journey_blueprintadd\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/journey/all/\n  method: get\n  operationId: get_new-endpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/journey/get/\n  method: get\n  operationId: get_journey_blueprintget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/journey/update/\n  method: post\n  operationId: post_journey_blueprintupdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /{username}/{token}/json/order/add/\n  method: post\n  operationId: post_{username}{token}jsonorderadd\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{username}/{token}/json/order/all/\n  method: get\n  operationId: get_{username}{token}jsonorderall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/order/get/\n  method: get\n  operationId: get_{username}{token}jsonorderget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/order/record/\n\
  \  method: post\n  operationId: post_{username}{token}jsonorderrecord\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{username}/{token}/json/order/update/\n  method: post\n  operationId: post_new-endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{username}/{token}/json/orders/bulk/{chain_id}/finalize/\n  method: post\n  operationId: post_username-token-json-orders-bulk-chain-id-finalize\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{username}/{token}/json/referral_attribution/all/\n  method: get\n  operationId: get_{username}{token}jsonreferral_attributionall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/referral_attribution/get/\n  method: get\n  operationId: 'get_{username}{token}jsonreferral_attributionget '\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/referral_attribution/record/\n  method: post\n  operationId: post_{username}{token}jsonreferral_attributionadd\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{username}/{token}/json/referral_attribution/set_active/\n  method: post\n  operationId: post_{username}{token}jsonreferral_attributionset_active\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{username}/{token}/json/referral_attribution/update/\n  method: post\n  operationId: post_{username}{token}jsonreferral_attributionupdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{username}/{token}/json/reward/all/\n  method: get\n  operationId: get_{username}{token}jsonrewardall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{username}/{token}/json/shortcode/get/\n  method: get\n  operationId: shortcodeget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getambassador-com/agentic-access/getambassador-com-agentic-access.yml
summary_line: 31 operations · 15 acting
tags:
- Company
- Referral Marketing
- Affiliate Marketing
- Customer Loyalty
- Marketing Automation
- Software-as-a-Service
---
