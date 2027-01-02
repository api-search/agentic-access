---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 18
api_specs:
- filename: fundraiseup-events-api-openapi.yml
  format: yaml
  label: Fundraise Up Events API
  slug: fundraiseup-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundraiseup/openapi/fundraiseup-events-api-openapi.yml
- filename: fundraiseup-recurring-plans-api-openapi.yml
  format: yaml
  label: Fundraise Up Recurring Plans API
  slug: fundraiseup-recurring-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundraiseup/openapi/fundraiseup-recurring-plans-api-openapi.yml
- filename: fundraiseup-supporters-api-openapi.yml
  format: yaml
  label: Fundraise Up Supporters API
  slug: fundraiseup-supporters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundraiseup/openapi/fundraiseup-supporters-api-openapi.yml
- filename: fundraiseup-access-links-api-openapi.yml
  format: yaml
  label: Fundraise Up Access links API
  slug: fundraiseup-access-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundraiseup/openapi/fundraiseup-access-links-api-openapi.yml
- filename: fundraiseup-campaigns-api-openapi.yml
  format: yaml
  label: Fundraise Up Campaigns API
  slug: fundraiseup-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundraiseup/openapi/fundraiseup-campaigns-api-openapi.yml
- filename: fundraiseup-designation-configurations-api-openapi.yml
  format: yaml
  label: Fundraise Up Designation configurations API
  slug: fundraiseup-designation-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundraiseup/openapi/fundraiseup-designation-configurations-api-openapi.yml
- filename: fundraiseup-designation-groups-api-openapi.yml
  format: yaml
  label: Fundraise Up Designation groups API
  slug: fundraiseup-designation-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundraiseup/openapi/fundraiseup-designation-groups-api-openapi.yml
- filename: fundraiseup-designations-api-openapi.yml
  format: yaml
  label: Fundraise Up Designations API
  slug: fundraiseup-designations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundraiseup/openapi/fundraiseup-designations-api-openapi.yml
- filename: fundraiseup-fundraisers-api-openapi.yml
  format: yaml
  label: Fundraise Up Fundraisers API
  slug: fundraiseup-fundraisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundraiseup/openapi/fundraiseup-fundraisers-api-openapi.yml
- filename: fundraiseup-upgrade-links-api-openapi.yml
  format: yaml
  label: Fundraise Up Upgrade links API
  slug: fundraiseup-upgrade-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundraiseup/openapi/fundraiseup-upgrade-links-api-openapi.yml
- filename: fundraiseup-donations-api-openapi.yml
  format: yaml
  label: Fundraise Up Donations API
  slug: fundraiseup-donations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundraiseup/openapi/fundraiseup-donations-api-openapi.yml
- filename: fundraiseup-subaccounts-api-openapi.yml
  format: yaml
  label: Fundraise Up Subaccounts API
  slug: fundraiseup-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundraiseup/openapi/fundraiseup-subaccounts-api-openapi.yml
consequence_counts:
  read: 18
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fundraise Up Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 35
overview: 'Fundraise Up exposes 35 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fundraise Up
provider_slug: fundraiseup
slug: fundraiseup-agentic-access
source_filename: fundraiseup-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/fundraiseup-access-links-api-openapi.yml, openapi/fundraiseup-campaigns-api-openapi.yml,\n  openapi/fundraiseup-designation-configurations-api-openapi.yml, openapi/fundraiseup-designation-groups-api-openapi.yml,\n  openapi/fundraiseup-designations-api-openapi.yml, openapi/fundraiseup-donations-api-openapi.yml,\n  openapi/fundraiseup-events-api-openapi.yml, openapi/fundraiseup-fundraisers-api-openapi.yml,\n  openapi/fundraiseup-recurring-plans-api-openapi.yml, openapi/fundraiseup-supporters-api-openapi.yml,\n  openapi/fundraiseup-upgrade-links-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    acting: 17\n    connected: 18\n  by_consequence:\n\
  \    write: 17\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/donor_portal/access_links/supporters/{id}\n  method: post\n  operationId: CreateDonorAuthLinkBySupporterId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/donor_portal/access_links/recurring_plans/{id}\n  method: post\n  operationId: CreateDonorAuthLinkBySubscriptionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns\n  method: get\n  operationId: GetCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{id}\n  method: get\n  operationId: GetCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{id}/designations/assign\n  method: post\n  operationId: AssignDesignationsToCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{id}/designations/unassign\n  method: post\n  operationId: UnassignDesignationsFromCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/designation_configurations\n  method: get\n  operationId: GetDesignationConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/designation_configurations/{id}\n  method: get\n  operationId: GetDesignationConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/designation_groups\n  method: get\n  operationId: GetDesignationGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/designation_groups/{id}\n  method: get\n  operationId: GetDesignationGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/designation_groups/{id}/designations/assign\n  method: post\n  operationId: AssignDesignationsToGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/designation_groups/{id}/designations/unassign\n  method: post\n  operationId: UnassignDesignationsFromGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/designations\n  method: get\n  operationId: GetDesignations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/designations\n  method: post\n  operationId: CreateDesignation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/designations/{id}\n  method: get\n  operationId: GetDesignation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/designations/{id}\n  method: post\n  operationId: UpdateDesignation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/designations/{id}\n\
  \  method: delete\n  operationId: DeleteDesignation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/designations/batch/create\n  method: post\n  operationId: BatchCreateDesignations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/designations/batch/update\n  method: post\n  operationId: BatchUpdateDesignations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/designations/batch/delete\n  method: post\n  operationId: BatchDeleteDesignations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/donations\n  method: post\n  operationId: CreateDonation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/donations\n  method: get\n  operationId: GetDonations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/donations/{id}\n  method: post\n  operationId: UpdateDonation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/donations/{id}\n  method: get\n  operationId: GetDonation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/donations/fee\n  method: get\n  operationId: GetDonationFee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: GetEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/fundraisers\n  method: post\n  operationId: CreateFundraiser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fundraisers\n  method: get\n  operationId: GetFundraisers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fundraisers/{id}\n  method: post\n  operationId: UpdateFundraiser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fundraisers/{id}\n  method: get\n  operationId: GetFundraiser\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recurring_plans\n  method: get\n  operationId: GetRecurringPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recurring_plans/{id}\n  method: get\n  operationId: GetRecurringPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/supporters\n  method: get\n  operationId: GetSupporters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/supporters/{id}\n  method: get\n  operationId: GetSupporter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v1/upgrade_links/donations/{id}\n  method: post\n  operationId: CreateUpgradeLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fundraiseup/agentic-access/fundraiseup-agentic-access.yml
summary_line: 35 operations · 17 acting
tags:
- Fundraising
- Donations
- Non-Profit
- Payments
- Recurring Giving
- Donor Management
---
