---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 3
api_specs:
- filename: activatedinsights-com-compliance-report-api-openapi.yml
  format: yaml
  label: Activated Insights Compliance Report API
  slug: activatedinsights-com-compliance-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activatedinsights-com/openapi/activatedinsights-com-compliance-report-api-openapi.yml
- filename: activatedinsights-com-locations-api-openapi.yml
  format: yaml
  label: Activated Insights Locations API
  slug: activatedinsights-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activatedinsights-com/openapi/activatedinsights-com-locations-api-openapi.yml
- filename: activatedinsights-com-organizations-api-openapi.yml
  format: yaml
  label: Activated Insights Organizations API
  slug: activatedinsights-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activatedinsights-com/openapi/activatedinsights-com-organizations-api-openapi.yml
- filename: activatedinsights-com-practitioner-groups-api-openapi.yml
  format: yaml
  label: Activated Insights Practitioner Groups API
  slug: activatedinsights-com-practitioner-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activatedinsights-com/openapi/activatedinsights-com-practitioner-groups-api-openapi.yml
- filename: activatedinsights-com-practitioners-api-openapi.yml
  format: yaml
  label: Activated Insights Practitioners API
  slug: activatedinsights-com-practitioners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activatedinsights-com/openapi/activatedinsights-com-practitioners-api-openapi.yml
- filename: activatedinsights-com-sign-in-url-api-openapi.yml
  format: yaml
  label: Activated Insights Sign In Url API
  slug: activatedinsights-com-sign-in-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activatedinsights-com/openapi/activatedinsights-com-sign-in-url-api-openapi.yml
consequence_counts:
  read: 3
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Activated Insights Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Activated Insights exposes 8 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Activated Insights
provider_slug: activatedinsights-com
slug: activatedinsights-com-agentic-access
source_filename: activatedinsights-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/activatedinsights-com-careacademy-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 5\n    connected: 3\n  by_consequence:\n    write: 5\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /organizations/{organizationIntegrationId}\n  method: post\n  operationId: createOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationIntegrationId}\n  method: put\n \
  \ operationId: linkOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /practitioner_groups/{organizationIntegrationId}/{locationId}\n  method: get\n  operationId: listPractitionerGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /locations/{organizationIntegrationId}\n  method: post\n  operationId: createOrLinkLocations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sign_in_url\n  method: get\n  operationId:\
  \ getSignInUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compliance_report/{organizationIntegrationId}\n  method: get\n  operationId: getComplianceReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /practitioners\n  method: post\n  operationId: createPractitioner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /practitioners/{integrationId}\n  method: put\n  operationId: updatePractitioner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/activatedinsights-com/agentic-access/activatedinsights-com-agentic-access.yml
summary_line: 8 operations · 5 acting
tags:
- Company
- Healthcare
- Home Care
- Senior Living
- Training
- Compliance
- Employee Engagement
- Surveys
- Recruiting
- Workforce Management
---
