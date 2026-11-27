---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 17
api_specs:
- filename: gandi-authorization-api-openapi.yml
  format: yaml
  label: Gandi Authorization API
  slug: gandi-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gandi/openapi/gandi-authorization-api-openapi.yml
- filename: gandi-availability-api-openapi.yml
  format: yaml
  label: Gandi Availability API
  slug: gandi-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gandi/openapi/gandi-availability-api-openapi.yml
- filename: gandi-dnssec-api-openapi.yml
  format: yaml
  label: Gandi DNSSEC API
  slug: gandi-dnssec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gandi/openapi/gandi-dnssec-api-openapi.yml
- filename: gandi-domains-api-openapi.yml
  format: yaml
  label: Gandi Domains API
  slug: gandi-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gandi/openapi/gandi-domains-api-openapi.yml
- filename: gandi-ownership-api-openapi.yml
  format: yaml
  label: Gandi Ownership API
  slug: gandi-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gandi/openapi/gandi-ownership-api-openapi.yml
- filename: gandi-records-api-openapi.yml
  format: yaml
  label: Gandi Records API
  slug: gandi-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gandi/openapi/gandi-records-api-openapi.yml
- filename: gandi-renewal-api-openapi.yml
  format: yaml
  label: Gandi Renewal API
  slug: gandi-renewal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gandi/openapi/gandi-renewal-api-openapi.yml
- filename: gandi-trademark-api-openapi.yml
  format: yaml
  label: Gandi Trademark API
  slug: gandi-trademark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gandi/openapi/gandi-trademark-api-openapi.yml
- filename: gandi-tsig-api-openapi.yml
  format: yaml
  label: Gandi TSIG API
  slug: gandi-tsig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gandi/openapi/gandi-tsig-api-openapi.yml
- filename: gandi-utilities-api-openapi.yml
  format: yaml
  label: Gandi Utilities API
  slug: gandi-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gandi/openapi/gandi-utilities-api-openapi.yml
- filename: gandi-zone-transfers-api-openapi.yml
  format: yaml
  label: Gandi Zone Transfers API
  slug: gandi-zone-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gandi/openapi/gandi-zone-transfers-api-openapi.yml
consequence_counts:
  physical: 4
  read: 17
  safety-critical: 1
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Gandi Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /domains/{domain}/authinfo
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /domains/{fqdn}/axfr/slaves/{ip}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /domains/{fqdn}/axfr/slaves/{ip}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /domains/{fqdn}/axfr/tsig/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /domains/{fqdn}/axfr/tsig/{id}
operation_count: 35
overview: 'Gandi exposes 35 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 13 write, 4 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gandi
provider_slug: gandi
slug: gandi-agentic-access
source_filename: gandi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gandi-authorization-api-openapi.yml, openapi/gandi-availability-api-openapi.yml,\n  openapi/gandi-dnssec-api-openapi.yml, openapi/gandi-domains-api-openapi.yml, openapi/gandi-ownership-api-openapi.yml,\n  openapi/gandi-records-api-openapi.yml, openapi/gandi-renewal-api-openapi.yml, openapi/gandi-trademark-api-openapi.yml,\n  openapi/gandi-tsig-api-openapi.yml, openapi/gandi-utilities-api-openapi.yml, openapi/gandi-zone-transfers-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    acting: 18\n    connected: 17\n  by_consequence:\n    safety-critical: 1\n    read: 17\n    write: 13\n    physical: 4\n  human_in_the_loop_required: 1\noperations:\n\
  - path: /domains/{domain}/authinfo\n  method: put\n  operationId: putDomainsByDomainAuthinfo\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /check\n  method: get\n  operationId: getCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{fqdn}/keys\n  method: get\n  operationId: getDomainsByFqdnKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{fqdn}/keys\n  method: post\n  operationId: postDomainsByFqdnKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{fqdn}/keys/{id}\n  method: get\n  operationId: getDomainsByFqdnKeysById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{fqdn}/keys/{id}\n  method: patch\n  operationId: patchDomainsByFqdnKeysById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{fqdn}/keys/{id}\n  method: delete\n  operationId: deleteDomainsByFqdnKeysById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains\n  method: get\n  operationId: getDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains\n  method: post\n  operationId: postDomains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{domain}\n  method: get\n  operationId: getDomainsByDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{domain}\n  method: delete\n  operationId: deleteDomainsByDomain\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{fqdn}\n  method: get\n  operationId: getDomainsByFqdn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{fqdn}\n  method: patch\n  operationId: patchDomainsByFqdn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{fqdn}/nameservers\n  method: get\n  operationId: getDomainsByFqdnNameservers\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changeowner/{domain}\n  method: post\n  operationId: postChangeownerByDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /changeowner/{domain}\n  method: get\n  operationId: getChangeownerByDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changeowner/{domain}/foa\n  method: post\n  operationId: postChangeownerByDomainFoa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{fqdn}/records\n  method: get\n  operationId: getDomainsByFqdnRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{fqdn}/records\n  method: post\n  operationId: postDomainsByFqdnRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{fqdn}/records\n  method: put\n  operationId: putDomainsByFqdnRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /domains/{fqdn}/records\n  method: delete\n  operationId: deleteDomainsByFqdnRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{fqdn}/records/{rrset_name}\n  method: get\n  operationId: getDomainsByFqdnRecordsByRrsetName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{domain}/autorenew\n  method: patch\n  operationId: patchDomainsByDomainAutorenew\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /domains/{domain}/claims\n  method: get\n  operationId: getDomainsByDomainClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /axfr/tsig\n  method: get\n  operationId: getAxfrTsig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /axfr/tsig\n  method: post\n  operationId: postAxfrTsig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /axfr/tsig/{id}\n  method: get\n  operationId: getAxfrTsigById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /axfr/tsig/{id}/config/{software}\n  method: get\n  operationId: getAxfrTsigByIdConfigBySoftware\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/rrtypes\n  method: get\n  operationId: getDnsRrtypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{fqdn}/axfr/slaves/{ip}\n  method: get\n  operationId: getDomainsByFqdnAxfrSlavesByIp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{fqdn}/axfr/slaves/{ip}\n  method: put\n  operationId: putDomainsByFqdnAxfrSlavesByIp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{fqdn}/axfr/slaves/{ip}\n  method: delete\n  operationId: deleteDomainsByFqdnAxfrSlavesByIp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{fqdn}/axfr/tsig/{id}\n  method: get\n  operationId: getDomainsByFqdnAxfrTsigById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{fqdn}/axfr/tsig/{id}\n  method: put\n  operationId: putDomainsByFqdnAxfrTsigById\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{fqdn}/axfr/tsig/{id}\n  method: delete\n  operationId: deleteDomainsByFqdnAxfrTsigById\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gandi/agentic-access/gandi-agentic-access.yml
summary_line: 35 operations · 18 acting · 1 human-in-the-loop
tags:
- DNS
- Domains
- Domain Registrar
- Email
- Hosting
- Certificates
---
