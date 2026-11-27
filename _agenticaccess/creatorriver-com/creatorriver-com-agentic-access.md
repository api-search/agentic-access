---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 12
api_specs:
- filename: creatorriver-com-account-api-openapi.yml
  format: yaml
  label: Creator River Account API
  slug: creatorriver-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorriver-com/openapi/creatorriver-com-account-api-openapi.yml
- filename: creatorriver-com-campaigns-api-openapi.yml
  format: yaml
  label: Creator River Campaigns API
  slug: creatorriver-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorriver-com/openapi/creatorriver-com-campaigns-api-openapi.yml
- filename: creatorriver-com-contacts-api-openapi.yml
  format: yaml
  label: Creator River Contacts API
  slug: creatorriver-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorriver-com/openapi/creatorriver-com-contacts-api-openapi.yml
- filename: creatorriver-com-conversations-api-openapi.yml
  format: yaml
  label: Creator River Conversations API
  slug: creatorriver-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorriver-com/openapi/creatorriver-com-conversations-api-openapi.yml
- filename: creatorriver-com-creators-api-openapi.yml
  format: yaml
  label: Creator River Creators API
  slug: creatorriver-com-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorriver-com/openapi/creatorriver-com-creators-api-openapi.yml
- filename: creatorriver-com-emails-api-openapi.yml
  format: yaml
  label: Creator River Emails API
  slug: creatorriver-com-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorriver-com/openapi/creatorriver-com-emails-api-openapi.yml
- filename: creatorriver-com-searches-api-openapi.yml
  format: yaml
  label: Creator River Searches API
  slug: creatorriver-com-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorriver-com/openapi/creatorriver-com-searches-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Creator River Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /campaigns/{campaignId}/creators/{creatorId}/emails
operation_count: 26
overview: 'Creator River exposes 26 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 13 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Creator River
provider_slug: creatorriver-com
slug: creatorriver-com-agentic-access
source_filename: creatorriver-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/creatorriver-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 12\n    acting: 14\n  by_consequence:\n    read: 12\n    write: 13\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /searches\n  method: post\n  operationId: search_creators\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /searches\n  method: get\n  operationId: list_searches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/browse\n  method: get\n  operationId: browse_creators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/lookup\n  method: get\n  operationId: find_creator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/{creatorId}/similar\n  method: post\n  operationId: find_similar_creators\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /searches/{searchId}\n  method: get\n  operationId: get_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /searches/{searchId}\n  method: patch\n  operationId: update_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /searches/filters\n  method: get\n  operationId: get_search_filters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /searches/{searchId}/export\n  method: get\n  operationId: export_search\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/{creatorId}\n  method: get\n  operationId: get_creator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/{creatorId}/unlock\n  method: post\n  operationId: unlock_creator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /creators/{creatorId}/save\n  method: post\n  operationId: save_creator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /creators/{creatorId}/save\n  method: delete\n  operationId: unsave_creator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /creators/saved\n  method: get\n  operationId: list_saved_creators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: get\n  operationId: list_campaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: post\n  operationId: create_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}\n  method: patch\n  operationId: update_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/status\n  method: get\n  operationId: get_campaign_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaignId}/creators/{creatorId}\n  method: post\n  operationId: add_creator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/creators/{creatorId}/contact\n  method: post\n  operationId: reveal_contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/creators/{creatorId}/emails\n  method: post\n  operationId: send_email\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/creators/{creatorId}/conversation\n\
  \  method: get\n  operationId: get_conversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaignId}/creators/{creatorId}/replies\n  method: post\n  operationId: record_reply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/creators/{creatorId}/collaboration\n  method: post\n  operationId: confirm_collaboration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/creators/{creatorId}/exclusion\n\
  \  method: post\n  operationId: exclude_creator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/creatorriver-com/agentic-access/creatorriver-com-agentic-access.yml
summary_line: 26 operations · 14 acting
tags:
- Company
- Influencer Marketing
- Creator Search
- Influencer Outreach
- Email Finder
- YouTube
- TikTok
- Instagram
- MCP
- AI Agents
---
