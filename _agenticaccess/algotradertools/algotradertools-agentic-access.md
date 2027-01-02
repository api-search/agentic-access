---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 7
api_specs:
- filename: algotradertools-accounts-api-openapi.yml
  format: yaml
  label: Algo Trader Tools Accounts API
  slug: algotradertools-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algotradertools/openapi/algotradertools-accounts-api-openapi.yml
- filename: algotradertools-copiers-api-openapi.yml
  format: yaml
  label: Algo Trader Tools Copiers API
  slug: algotradertools-copiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algotradertools/openapi/algotradertools-copiers-api-openapi.yml
- filename: algotradertools-copy-events-api-openapi.yml
  format: yaml
  label: Algo Trader Tools Copy events API
  slug: algotradertools-copy-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algotradertools/openapi/algotradertools-copy-events-api-openapi.yml
- filename: algotradertools-followers-api-openapi.yml
  format: yaml
  label: Algo Trader Tools Followers API
  slug: algotradertools-followers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algotradertools/openapi/algotradertools-followers-api-openapi.yml
consequence_counts:
  read: 7
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Algo Trader Tools Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Algo Trader Tools exposes 16 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Algo Trader Tools
provider_slug: algotradertools
slug: algotradertools-agentic-access
source_filename: algotradertools-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/algotradertools-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 7\n    acting: 9\n  by_consequence:\n    read: 7\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/accounts\n  method: get\n  operationId: list_accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts\n  method: post\n  operationId: connect_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}\n  method: delete\n  operationId: disconnect_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}/reconnect\n  method: post\n  operationId: reconnect_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/copiers\n  method: get\n  operationId: list_copiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/copiers\n  method: post\n  operationId: create_copier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/copiers/{copier_id}\n  method: get\n  operationId: get_copier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/copiers/{copier_id}\n  method: patch\n  operationId: update_copier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/copiers/{copier_id}\n  method: delete\n  operationId: delete_copier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/copiers/{copier_id}/followers\n  method: get\n  operationId: list_followers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/copiers/{copier_id}/followers\n  method: post\n  operationId: add_follower\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/copiers/{copier_id}/followers/{follower_id}\n  method: get\n  operationId: get_follower\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/copiers/{copier_id}/followers/{follower_id}\n  method: patch\n  operationId: update_follower\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/copiers/{copier_id}/followers/{follower_id}\n  method: delete\n  operationId: remove_follower\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/copiers/{copier_id}/events\n  method: get\n  operationId: list_copy_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/algotradertools/agentic-access/algotradertools-agentic-access.yml
summary_line: 16 operations · 9 acting
tags:
- Trading
- Cloud
- Meta Trader
- Copy Trading
- Finance
---
