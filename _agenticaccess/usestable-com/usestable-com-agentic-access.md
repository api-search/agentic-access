---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 15
api_specs:
- filename: usestable-com-companies-api-openapi.yml
  format: yaml
  label: Stable Companies API
  slug: usestable-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-companies-api-openapi.yml
- filename: usestable-com-filings-api-openapi.yml
  format: yaml
  label: Stable Filings API
  slug: usestable-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-filings-api-openapi.yml
- filename: usestable-com-locations-api-openapi.yml
  format: yaml
  label: Stable Locations API
  slug: usestable-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-locations-api-openapi.yml
- filename: usestable-com-mail-items-api-openapi.yml
  format: yaml
  label: Stable Mail Items API
  slug: usestable-com-mail-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-mail-items-api-openapi.yml
- filename: usestable-com-shipments-api-openapi.yml
  format: yaml
  label: Stable Shipments API
  slug: usestable-com-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-shipments-api-openapi.yml
- filename: usestable-com-tags-api-openapi.yml
  format: yaml
  label: Stable Tags API
  slug: usestable-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-tags-api-openapi.yml
- filename: usestable-com-teams-api-openapi.yml
  format: yaml
  label: Stable Teams API
  slug: usestable-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-teams-api-openapi.yml
consequence_counts:
  physical: 1
  read: 15
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Stable Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/shipments
operation_count: 37
overview: 'Stable exposes 37 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 21 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Stable
provider_slug: usestable-com
slug: usestable-com-agentic-access
source_filename: usestable-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/usestable-com-stable-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    acting: 22\n    connected: 15\n  by_consequence:\n    write: 21\n    read: 15\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/companies\n  method: post\n  operationId: createCompany.post.v1/companies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies\n  method: get\n  operationId: getCompanies.get.v1/companies\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{id}/jurisdictions/{jurisdiction}/filings\n  method: post\n  operationId: createFiling.post.v1/companies/{id}/jurisdictions/{jurisdiction}/filings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{id}/jurisdictions/{jurisdiction}/filings\n  method: get\n  operationId: getJurisdictionFilings.get.v1/companies/{id}/jurisdictions/{jurisdiction}/filings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations\n  method: post\n  operationId: createLocation.post.v1/locations\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations\n  method: get\n  operationId: getLocations.get.v1/locations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{id}/onboard/signature-packet\n  method: post\n  operationId: createOnboardLocationSignaturePacket.post.v1/locations/{id}/onboard/signature-packet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{id}/onboard/signature-packet\n\
  \  method: delete\n  operationId: deleteOnboardLocationSignaturePacket.delete.v1/locations/{id}/onboard/signature-packet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{id}/onboard/signature-packet\n  method: get\n  operationId: getOnboardLocationSignaturePacket.get.v1/locations/{id}/onboard/signature-packet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shipments\n  method: post\n  operationId: createShipments.post.v1/shipments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tags\n  method: post\n  operationId: createTags.post.v1/tags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tags\n  method: delete\n  operationId: deleteTags.delete.v1/tags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tags\n  method: get\n  operationId: getTags.get.v1/tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams\n  method: post\n  operationId: createTeams.post.v1/teams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams\n  method: delete\n  operationId: deleteTeams.delete.v1/teams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams\n  method: get\n  operationId: getTeams.get.v1/teams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{id}/deactivate\n\
  \  method: post\n  operationId: deactivateCompany.post.v1/companies/{id}/deactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{id}/deactivate\n  method: post\n  operationId: deactivateLocation.post.v1/locations/{id}/deactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{id}\n  method: get\n  operationId: getCompany.get.v1/companies/{id}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/companies/{id}\n  method: patch\n  operationId: updateCompany.patch.v1/companies/{id}\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{id}/filings\n  method: get\n  operationId: getCompanyFilings.get.v1/companies/{id}/filings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{id}/jurisdictions/{jurisdiction}/filing-types/{filingType}/filing-speeds/{filingSpeed}\n  method: get\n  operationId: getFilingSpeed.get.v1/companies/{id}/jurisdictions/{jurisdiction}/filing-types/{filingType}/filing-speeds/{filingSpeed}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{id}/jurisdictions/{jurisdiction}/filing-types/{filingType}/filing-speeds\n  method: get\n  operationId: getFilingSpeeds.get.v1/companies/{id}/jurisdictions/{jurisdiction}/filing-types/{filingType}/filing-speeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{id}/jurisdictions/{jurisdiction}/filing-types\n  method: get\n  operationId: getFilingTypes.get.v1/companies/{id}/jurisdictions/{jurisdiction}/filing-types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{id}\n  method: get\n  operationId: getLocation.get.v1/locations/{id}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mail-items/{id}\n\
  \  method: get\n  operationId: getMailItem.get.v1/mail-items/{id}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mail-items\n  method: get\n  operationId: getMailItems.get.v1/mail-items\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shipping-methods\n  method: post\n  operationId: getShippingMethods.post.v1/shipping-methods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{id}/onboard/session\n  method: post\n  operationId: onboardLocation.post.v1/locations/{id}/onboard/session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{id}/onboard/prefill\n  method: post\n  operationId: onboardLocationPrefill.post.v1/locations/{id}/onboard/prefill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/locations/{id}/onboard/upload-urls\n  method: post\n  operationId: onboardLocationUploadUrls.post./v1/locations/{id}/onboard/upload-urls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/teams/{id}\n  method: put\n  operationId: renameTeam.put.v1/teams/{id}\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mail-items/scan\n  method: post\n  operationId: scanMailItems.post.v1/mail-items/scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mail-items/tags\n  method: post\n  operationId: setMailItemsTags.post.v1/mail-items/tags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1/mail-items/teams\n  method: post\n  operationId: setMailItemsTeams.post.v1/mail-items/teams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mail-items/shred\n  method: post\n  operationId: shredMailItems.post.v1/mail-items/shred\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tags/{id}\n  method: put\n  operationId: updateTag.put.v1/tags/{id}\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/usestable-com/agentic-access/usestable-com-agentic-access.yml
summary_line: 37 operations · 22 acting
tags:
- Company
- Virtual Mailbox
- Business Address
- Registered Agent
- Compliance
- Mail Scanning
- Embedded Platforms
---
