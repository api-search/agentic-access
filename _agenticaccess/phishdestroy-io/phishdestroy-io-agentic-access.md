---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 21
api_specs:
- filename: phishdestroy-io-agent-protocols-api-openapi.yml
  format: yaml
  label: PhishDestroy Agent Protocols API
  slug: phishdestroy-io-agent-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-agent-protocols-api-openapi.yml
- filename: phishdestroy-io-check-api-openapi.yml
  format: yaml
  label: PhishDestroy Check API
  slug: phishdestroy-io-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-check-api-openapi.yml
- filename: phishdestroy-io-intelligence-api-openapi.yml
  format: yaml
  label: PhishDestroy Intelligence API
  slug: phishdestroy-io-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-intelligence-api-openapi.yml
- filename: phishdestroy-io-meta-api-openapi.yml
  format: yaml
  label: PhishDestroy Meta API
  slug: phishdestroy-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-meta-api-openapi.yml
- filename: phishdestroy-io-probe-api-openapi.yml
  format: yaml
  label: PhishDestroy Probe API
  slug: phishdestroy-io-probe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-probe-api-openapi.yml
- filename: phishdestroy-io-report-intake-api-openapi.yml
  format: yaml
  label: PhishDestroy Report intake API
  slug: phishdestroy-io-report-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-report-intake-api-openapi.yml
- filename: phishdestroy-io-search-api-openapi.yml
  format: yaml
  label: PhishDestroy Search API
  slug: phishdestroy-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-search-api-openapi.yml
- filename: phishdestroy-io-stats-api-openapi.yml
  format: yaml
  label: PhishDestroy Stats API
  slug: phishdestroy-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-stats-api-openapi.yml
- filename: phishdestroy-io-feeds-api-openapi.yml
  format: yaml
  label: PhishDestroy Feeds API
  slug: phishdestroy-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishdestroy-io/openapi/phishdestroy-io-feeds-api-openapi.yml
consequence_counts:
  read: 21
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PhishDestroy Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'PhishDestroy exposes 26 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PhishDestroy
provider_slug: phishdestroy-io
slug: phishdestroy-io-agentic-access
source_filename: phishdestroy-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/phishdestroy-io-cti-openapi.yml, openapi/phishdestroy-io-destroy-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 21\n    acting: 5\n  by_consequence:\n    read: 21\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/stats.php\n  method: get\n  operationId: getPlatformStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats-cti.php\n  method: get\n  operationId: getCtiStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/probe.php\n  method: get\n  operationId: probeDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp.php\n  method: post\n  operationId: mcpRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/a2a.php\n  method: post\n  operationId: a2aRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feed.xml\n  method: get\n  operationId: getDomainReportFeed\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed-threats.xml\n  method: get\n  operationId: getThreatFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed-news.xml\n  method: get\n  operationId: getNewsFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/report/session\n  method: get\n  operationId: reportSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/report/submit\n  method: post\n  operationId: reportSubmit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/report/status\n  method: get\n  operationId: reportStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check\n  method: get\n  operationId: checkDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check/bulk\n  method: post\n  operationId: bulkCheckDomains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: get\n  operationId: searchDomains\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: getStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feeds\n  method: get\n  operationId: listFeeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feed/{list}\n  method: get\n  operationId: getDomainFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feed/{list}.{format}\n  method: get\n  operationId:\
  \ downloadDomainFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feed/{list}/delta\n  method: get\n  operationId: getFeedDelta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intel\n  method: get\n  operationId: getDomainIntel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/similar\n  method: get\n  operationId: getSimilarDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaign\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/investigate\n  method: get\n  operationId: investigateDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intel/search\n  method: get\n  operationId: searchThreatIntel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/phishdestroy-io/agentic-access/phishdestroy-io-agentic-access.yml
summary_line: 26 operations · 5 acting
tags:
- Company
- Cybersecurity
- Threat Intelligence
- Phishing
- Blocklists
- Domains
- MCP
- Open Data
---
