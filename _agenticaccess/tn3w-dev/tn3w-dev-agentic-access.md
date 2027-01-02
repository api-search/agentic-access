---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 47
api_specs:
- filename: tn3w-dev-any-address-api-openapi.yml
  format: yaml
  label: TN3W Any address API
  slug: tn3w-dev-any-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-any-address-api-openapi.yml
- filename: tn3w-dev-connect-the-dots-api-openapi.yml
  format: yaml
  label: TN3W Connect the dots API
  slug: tn3w-dev-connect-the-dots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-connect-the-dots-api-openapi.yml
- filename: tn3w-dev-day-api-openapi.yml
  format: yaml
  label: TN3W Day API
  slug: tn3w-dev-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-day-api-openapi.yml
- filename: tn3w-dev-hour-api-openapi.yml
  format: yaml
  label: TN3W Hour API
  slug: tn3w-dev-hour-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-hour-api-openapi.yml
- filename: tn3w-dev-minute-api-openapi.yml
  format: yaml
  label: TN3W Minute API
  slug: tn3w-dev-minute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-minute-api-openapi.yml
- filename: tn3w-dev-probe-api-openapi.yml
  format: yaml
  label: TN3W Probe API
  slug: tn3w-dev-probe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-probe-api-openapi.yml
- filename: tn3w-dev-robots-txt-api-openapi.yml
  format: yaml
  label: TN3W Robots.txt API
  slug: tn3w-dev-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-robots-txt-api-openapi.yml
- filename: tn3w-dev-status-api-openapi.yml
  format: yaml
  label: TN3W Status API
  slug: tn3w-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-status-api-openapi.yml
- filename: tn3w-dev-traffic-day-api-openapi.yml
  format: yaml
  label: TN3W Traffic Day API
  slug: tn3w-dev-traffic-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-traffic-day-api-openapi.yml
- filename: tn3w-dev-traffic-hour-api-openapi.yml
  format: yaml
  label: TN3W Traffic Hour API
  slug: tn3w-dev-traffic-hour-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-traffic-hour-api-openapi.yml
- filename: tn3w-dev-user-agents-api-openapi.yml
  format: yaml
  label: TN3W User agents API
  slug: tn3w-dev-user-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-user-agents-api-openapi.yml
- filename: tn3w-dev-world-api-openapi.yml
  format: yaml
  label: TN3W World API
  slug: tn3w-dev-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-world-api-openapi.yml
- filename: tn3w-dev-your-address-api-openapi.yml
  format: yaml
  label: TN3W Your address API
  slug: tn3w-dev-your-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tn3w-dev/openapi/tn3w-dev-your-address-api-openapi.yml
consequence_counts:
  read: 47
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TN3W Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 50
overview: 'TN3W exposes 50 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 47 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TN3W
provider_slug: tn3w-dev
slug: tn3w-dev-agentic-access
source_filename: tn3w-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tn3w-dev-iplore-openapi.yml, openapi/tn3w-dev-status-openapi.yml, openapi/tn3w-dev-uaid-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    connected: 47\n    acting: 3\n  by_consequence:\n    read: 47\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /lookup/{address}\n  method: get\n  operationId: lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /country/{address}\n  method: get\n  operationId: country\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /ptr/{address}\n  method: get\n  operationId: ptr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookup\n  method: get\n  operationId: ownLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ip\n  method: get\n  operationId: ownAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /country\n  method: get\n  operationId: ownCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/batch\n  method: get\n  operationId: batch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/batch\n  method: post\n  operationId: batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/shared\n  method: get\n  operationId: shared\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/websites\n  method: get\n  operationId: findWebsites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/networks\n  method: get\n  operationId: findNetworks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/companies\n  method: get\n  operationId: findCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/path\n  method: get\n  operationId: path\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/summary\n  method: post\n  operationId: summary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/report\n  method:\
  \ get\n  operationId: whereToReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/overview\n  method: get\n  operationId: overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sources\n  method: get\n  operationId: sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/downloads\n  method: get\n  operationId: downloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ip/{address}\n  method: get\n  operationId: describeAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/ip/{address}/detection\n  method: get\n  operationId: addressDetection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/network/{address}/{length}\n  method: get\n  operationId: describeNetwork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/network/{address}/{length}/{list}\n  method: get\n  operationId: networkList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/domain/{name}\n  method: get\n  operationId: describeDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/domain/{name}/registration\n  method: get\n\
  \  operationId: domainRegistration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/domain/{name}/detection\n  method: get\n  operationId: domainDetection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/domain/{name}/similar\n  method: get\n  operationId: similarDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/domain/{name}/check\n  method: get\n  operationId: checkDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/email/{address}\n  method: get\n  operationId: checkEmail\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/email\n  method: post\n  operationId: checkEmails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/dns/{host}\n  method: get\n  operationId: dnsRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{kind}/{id}\n  method: get\n  operationId: describe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{kind}/{id}/{list}\n  method: get\n  operationId: list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/minute/{range}\n  method: get\n  operationId: minute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/minute/latest\n  method: get\n  operationId: minuteLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hour/{range}\n  method: get\n  operationId: hour\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hour/latest\n  method: get\n  operationId: hourLatest\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/day/{range}\n  method: get\n  operationId: day\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/day/latest\n  method: get\n  operationId: dayLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/probe/{range}\n  method: get\n  operationId: probe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/probe/latest\n  method: get\n  operationId: probeLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/world/{range}\n  method:\
  \ get\n  operationId: world\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/world/latest\n  method: get\n  operationId: worldLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic-hour/{range}\n  method: get\n  operationId: trafficHour\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic-hour/latest\n  method: get\n  operationId: trafficHourLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic-day/{range}\n  method: get\n  operationId: trafficDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traffic-day/latest\n  method: get\n  operationId: trafficDayLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api\n  method: get\n  operationId: analyze\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/robots\n  method: get\n  operationId: robots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tn3w-dev/agentic-access/tn3w-dev-agentic-access.yml
summary_line: 50 operations · 3 acting
tags:
- IP Intelligence
- Geolocation
- DNS
- User Agents
- Bot Detection
- Threat Intelligence
- MCP
- Open Source
- Networking
---
