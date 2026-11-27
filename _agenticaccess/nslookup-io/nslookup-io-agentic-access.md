---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 5
api_specs:
- filename: nslookup-io-dns-api-openapi.yml
  format: yaml
  label: NSLookup.io DNS API
  slug: nslookup-io-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nslookup-io/openapi/nslookup-io-dns-api-openapi.yml
- filename: nslookup-io-geo-api-openapi.yml
  format: yaml
  label: NSLookup.io GEO API
  slug: nslookup-io-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nslookup-io/openapi/nslookup-io-geo-api-openapi.yml
- filename: nslookup-io-monitoring-api-openapi.yml
  format: yaml
  label: NSLookup.io Monitoring API
  slug: nslookup-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nslookup-io/openapi/nslookup-io-monitoring-api-openapi.yml
- filename: nslookup-io-security-api-openapi.yml
  format: yaml
  label: NSLookup.io Security API
  slug: nslookup-io-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nslookup-io/openapi/nslookup-io-security-api-openapi.yml
consequence_counts:
  read: 5
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NSLookup.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'NSLookup.io exposes 12 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NSLookup.io
provider_slug: nslookup-io
slug: nslookup-io-agentic-access
source_filename: nslookup-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nslookup-io-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 5\n    acting: 7\n  by_consequence:\n    read: 5\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/records\n  method: get\n  operationId: dnsLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/records/other\n  method: get\n  operationId: dnsRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/records/webservers\n  method:\
  \ post\n  operationId: webservers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/propagation\n  method: post\n  operationId: dnsPropagation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal-api/v1/certificates/check\n  method: post\n  operationId: sslCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal-api/v1/vmc/check\n  method: post\n  operationId: bimiVmc\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scanner-api/v1/security-scan\n  method: post\n  operationId: securityScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal-api/v1/uptime/check\n  method: post\n  operationId: uptimeCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal-api/v1/uptime/check-multi\n\
  \  method: post\n  operationId: uptimeCheckMulti\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/dns-health/{domain}\n  method: get\n  operationId: dnsHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dns-health/{domain}/og-image\n  method: get\n  operationId: dnsHealthOgImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal-api/v1/geo/check\n  method: post\n  operationId: geoChecker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nslookup-io/agentic-access/nslookup-io-agentic-access.yml
summary_line: 12 operations · 7 acting
tags:
- DNS
- Network Tools
- Monitoring
- Developers
---
