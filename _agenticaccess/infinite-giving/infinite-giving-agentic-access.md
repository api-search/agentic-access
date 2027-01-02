---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 9
api_specs:
- filename: infinite-giving-campaign-designations-api-openapi.yml
  format: yaml
  label: Infinite Giving Campaign Designations API
  slug: infinite-giving-campaign-designations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-campaign-designations-api-openapi.yml
- filename: infinite-giving-campaigns-api-openapi.yml
  format: yaml
  label: Infinite Giving Campaigns API
  slug: infinite-giving-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-campaigns-api-openapi.yml
- filename: infinite-giving-donations-api-openapi.yml
  format: yaml
  label: Infinite Giving Donations API
  slug: infinite-giving-donations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-donations-api-openapi.yml
- filename: infinite-giving-organizations-api-openapi.yml
  format: yaml
  label: Infinite Giving Organizations API
  slug: infinite-giving-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-organizations-api-openapi.yml
- filename: infinite-giving-users-api-openapi.yml
  format: yaml
  label: Infinite Giving Users API
  slug: infinite-giving-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-users-api-openapi.yml
consequence_counts:
  physical: 2
  read: 9
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Infinite Giving Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/donations/{id}/send_instructions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/donations/{id}/send_receipt
operation_count: 20
overview: 'Infinite Giving exposes 20 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 9 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Infinite Giving
provider_slug: infinite-giving
slug: infinite-giving-agentic-access
source_filename: infinite-giving-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/infinite-giving-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 9\n    acting: 11\n  by_consequence:\n    read: 9\n    write: 9\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/{user_id}/organizations\n  method: get\n  operationId: listUserOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - access\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{id}\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/campaigns\n  method: post\n  operationId: createCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/campaigns\n  method: get\n  operationId: listCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{id}\n\
  \  method: put\n  operationId: updateCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{id}\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{id}\n  method: delete\n  operationId: deleteCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{campaign_id}/designations\n\
  \  method: post\n  operationId: createCampaignDesignation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{campaign_id}/designations\n  method: get\n  operationId: listCampaignDesignations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/designations/{id}\n  method: put\n  operationId: updateCampaignDesignation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/designations/{id}\n  method: get\n  operationId: getCampaignDesignation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/designations/{id}\n  method: delete\n  operationId: deleteCampaignDesignation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{id}/publish\n  method: post\n  operationId: publishCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{id}/unpublish\n  method: post\n  operationId: unpublishCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/donations\n  method: get\n  operationId: listDonations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/donations/{id}\n  method: get\n  operationId: getDonation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/donations/{id}\n  method:\
  \ delete\n  operationId: deleteDonation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/donations/{id}/send_receipt\n  method: post\n  operationId: resendDonationReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - access\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/donations/{id}/send_instructions\n  method: post\n  operationId: resendDonationInstructions\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    scope:\n    - access\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/infinite-giving/agentic-access/infinite-giving-agentic-access.yml
summary_line: 20 operations · 11 acting
tags:
- Company
- Non-Profit
- Fintech
- Donations
- Financial Management
---
