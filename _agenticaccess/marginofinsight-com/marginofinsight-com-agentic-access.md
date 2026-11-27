---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: marginofinsight-com-account-api-openapi.yml
  format: yaml
  label: Margin of Insight Account API
  slug: marginofinsight-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginofinsight-com/openapi/marginofinsight-com-account-api-openapi.yml
- filename: marginofinsight-com-coverage-api-openapi.yml
  format: yaml
  label: Margin of Insight Coverage API
  slug: marginofinsight-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginofinsight-com/openapi/marginofinsight-com-coverage-api-openapi.yml
- filename: marginofinsight-com-research-api-openapi.yml
  format: yaml
  label: Margin of Insight Research API
  slug: marginofinsight-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginofinsight-com/openapi/marginofinsight-com-research-api-openapi.yml
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Margin of Insight Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Margin of Insight exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Margin of Insight
provider_slug: marginofinsight-com
slug: marginofinsight-com-agentic-access
source_filename: marginofinsight-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/marginofinsight-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /research/{ticker}/primer\n  method: get\n  operationId: getCompanyPrimer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /research/{ticker}/fundamental\n  method: get\n  operationId: getFundamentalAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /research/{ticker}/memo\n  method: get\n  operationId: getInvestmentMemo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coverage\n  method: get\n  operationId: listCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coverage/{ticker}\n  method: get\n  operationId: getCoverageMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coverage/request\n  method: post\n  operationId: requestCoverage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /well-known/spt\n  method: get\n  operationId: getSptDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/marginofinsight-com/agentic-access/marginofinsight-com-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Equity Research
- Financial Data
- AI Agents
- US‑Listed SEC Filers
---
