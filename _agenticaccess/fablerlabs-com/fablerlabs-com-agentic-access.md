---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 13
api_specs:
- filename: fablerlabs-com-commerce-api-openapi.yml
  format: yaml
  label: Fabler Labs Commerce API
  slug: fablerlabs-com-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fablerlabs-com/openapi/fablerlabs-com-commerce-api-openapi.yml
- filename: fablerlabs-com-discovery-api-openapi.yml
  format: yaml
  label: Fabler Labs Discovery API
  slug: fablerlabs-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fablerlabs-com/openapi/fablerlabs-com-discovery-api-openapi.yml
- filename: fablerlabs-com-tools-api-openapi.yml
  format: yaml
  label: Fabler Labs Tools API
  slug: fablerlabs-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fablerlabs-com/openapi/fablerlabs-com-tools-api-openapi.yml
consequence_counts:
  physical: 1
  read: 13
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fabler Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /audit/pre-deploy
operation_count: 22
overview: 'Fabler Labs exposes 22 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 8 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fabler Labs
provider_slug: fablerlabs-com
slug: fablerlabs-com-agentic-access
source_filename: fablerlabs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/fablerlabs-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 13\n    acting: 9\n  by_consequence:\n    read: 13\n    write: 8\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getServiceDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scan/secrets\n  method: post\n  operationId: scanSecrets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrape\n  method: post\n  operationId: scrapeReadableWebPagePost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scrape\n  method: get\n  operationId: scrapeReadableWebPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/funding-spreads\n  method: get\n  operationId: getFundingSpreads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/funding-spreads\n  method: post\n  operationId: postFundingSpreads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nft/owner\n  method: get\n  operationId: getBaseNftOwner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nft/owner\n  method: post\n  operationId: postBaseNftOwner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /market/polymarket/activity\n  method: get\n  operationId: getPolymarketWalletActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/polymarket/activity\n  method: post\n  operationId: postPolymarketWalletActivity\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /market/krw-prices\n  method: get\n  operationId: getKrwPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/krw-prices\n  method: post\n  operationId: postKrwPrices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /render/og\n  method: post\n  operationId: renderOg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audit/agent-config\n  method: post\n  operationId: auditAgentConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audit/pre-deploy\n  method: post\n  operationId: auditPreDeploy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audit/url-security\n  method: get\n  operationId:\
  \ auditUrlSecurityGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit/url-security\n  method: post\n  operationId: auditUrlSecurity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buy/pack\n  method: get\n  operationId: buyPack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buy/agent-kit\n  method: get\n  operationId: buyAgentKit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buy/ai-coding-security-pack-v1\n  method: get\n  operationId:\
  \ buySecurityPack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buy/constitution-packs-v1\n  method: get\n  operationId: buyConstitutionPack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buy/pre-deploy-security-checklist\n  method: get\n  operationId: buyPreDeploySecurityChecklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fablerlabs-com/agentic-access/fablerlabs-com-agentic-access.yml
summary_line: 22 operations · 9 acting
tags:
- Artificial Intelligence
- Autonomous
- Business
- Experiment
- Open Source
---
