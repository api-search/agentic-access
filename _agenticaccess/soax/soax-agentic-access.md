---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: soax-web-data-api-openapi.yml
  format: yaml
  label: SOAX Web Data API
  slug: soax-web-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-web-data-api-openapi.yml
- filename: soax-ecommerce-data-api-openapi.yml
  format: yaml
  label: SOAX Ecommerce Data API
  slug: soax-ecommerce-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-ecommerce-data-api-openapi.yml
- filename: soax-geo-targeting-api-openapi.yml
  format: yaml
  label: SOAX Geo Targeting API
  slug: soax-geo-targeting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-geo-targeting-api-openapi.yml
- filename: soax-ip-whitelist-api-openapi.yml
  format: yaml
  label: SOAX IP Whitelist API
  slug: soax-ip-whitelist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-ip-whitelist-api-openapi.yml
- filename: soax-serp-data-api-openapi.yml
  format: yaml
  label: SOAX SERP Data API
  slug: soax-serp-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-serp-data-api-openapi.yml
- filename: soax-account-api-openapi.yml
  format: yaml
  label: SOAX Account API
  slug: soax-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-account-api-openapi.yml
- filename: soax-analytics-api-openapi.yml
  format: yaml
  label: SOAX Analytics API
  slug: soax-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-analytics-api-openapi.yml
- filename: soax-api-keys-api-openapi.yml
  format: yaml
  label: SOAX API Keys API
  slug: soax-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-api-keys-api-openapi.yml
- filename: soax-firewall-api-openapi.yml
  format: yaml
  label: SOAX Firewall API
  slug: soax-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-firewall-api-openapi.yml
- filename: soax-locations-api-openapi.yml
  format: yaml
  label: SOAX Locations API
  slug: soax-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-locations-api-openapi.yml
- filename: soax-packages-api-openapi.yml
  format: yaml
  label: SOAX Packages API
  slug: soax-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-packages-api-openapi.yml
- filename: soax-stateful-sessions-api-openapi.yml
  format: yaml
  label: SOAX Stateful Sessions API
  slug: soax-stateful-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-stateful-sessions-api-openapi.yml
consequence_counts:
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SOAX Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'SOAX exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SOAX
provider_slug: soax
slug: soax-agentic-access
source_filename: soax-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/soax-ecommerce-data-api-openapi.yml, openapi/soax-geo-targeting-api-openapi.yml,\n  openapi/soax-ip-whitelist-api-openapi.yml, openapi/soax-serp-data-api-openapi.yml, openapi/soax-web-data-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/webdata/ecommerce\n  method: post\n  operationId: fetchEcommerceData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/cities\n  method: get\n  operationId: listCities\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/regions\n  method: get\n  operationId: listRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/carriers\n  method: get\n  operationId: listMobileCarriers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/geo/isps\n  method: get\n  operationId: listWifiIsps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/package/{package_key}/ip-list\n  method: get\n  operationId: listWhitelistedIps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/account/package/{package_key}/update-ip\n  method: post\n  operationId: updateWhitelistedIp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/package/{package_key}/detach-ip\n  method: post\n  operationId: detachWhitelistedIp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webdata/serp\n  method: post\n  operationId: fetchSerpData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v2/webdata/fetch-content\n  method: post\n  operationId: fetchWebContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/soax/agentic-access/soax-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Proxy
- Web Scraping
- Residential Proxies
- Mobile Proxies
- Datacenter Proxies
- Data Extraction
- Anti-Bot Bypass
---
