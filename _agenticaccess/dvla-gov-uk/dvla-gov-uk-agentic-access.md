---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 4
api_specs:
- filename: dvla-gov-uk-authenticate-user-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Authenticate User API
  slug: dvla-gov-uk-authenticate-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-authenticate-user-api-openapi.yml
- filename: dvla-gov-uk-change-api-key-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Change API Key API
  slug: dvla-gov-uk-change-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-change-api-key-api-openapi.yml
- filename: dvla-gov-uk-change-password-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Change Password API
  slug: dvla-gov-uk-change-password-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-change-password-api-openapi.yml
- filename: dvla-gov-uk-full-driver-enquiry-api-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Full Driver Enquiry API
  slug: dvla-gov-uk-full-driver-enquiry-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-full-driver-enquiry-api-api-openapi.yml
- filename: dvla-gov-uk-new-password-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) New Password API
  slug: dvla-gov-uk-new-password-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-new-password-api-openapi.yml
- filename: dvla-gov-uk-print-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Print API
  slug: dvla-gov-uk-print-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-print-api-openapi.yml
- filename: dvla-gov-uk-renewal-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Renewal API
  slug: dvla-gov-uk-renewal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-renewal-api-openapi.yml
- filename: dvla-gov-uk-vehicle-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Vehicle API
  slug: dvla-gov-uk-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-vehicle-api-openapi.yml
- filename: dvla-gov-uk-vehicle-keeper-api-openapi.yml
  format: yaml
  label: Driver and Vehicle Licensing Agency (DVLA) Vehicle Keeper API
  slug: dvla-gov-uk-vehicle-keeper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dvla-gov-uk/openapi/dvla-gov-uk-vehicle-keeper-api-openapi.yml
consequence_counts:
  read: 4
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Driver and Vehicle Licensing Agency (DVLA) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Driver and Vehicle Licensing Agency (DVLA) exposes 12 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Driver and Vehicle Licensing Agency (DVLA)
provider_slug: dvla-gov-uk
slug: dvla-gov-uk-agentic-access
source_filename: dvla-gov-uk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/dvla-gov-uk-authentication-api-openapi.yml, openapi/dvla-gov-uk-driver-view-openapi.yml,\n  openapi/dvla-gov-uk-driving-licence-renewal-openapi.yml, openapi/dvla-gov-uk-kadoe-openapi.yml,\n  openapi/dvla-gov-uk-print-request-openapi.yml, openapi/dvla-gov-uk-vehicle-enquiry-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 8\n    connected: 4\n  by_consequence:\n    write: 8\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/authenticate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/password\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/new-password\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/new-api-key\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/driving-licences/retrieve\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/drivers/renewal\n  method: post\n  operationId: POST-Drivers-Renewal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vehicle-keeper\n  method: post\n  operationId: getVehicleKeeper\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/print/files/upload-url\n\
  \  method: get\n  operationId: GET-File-Upload-Url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/print/jobs\n  method: post\n  operationId: POST-Create-Print-Job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/print/jobs/{jobId}\n  method: get\n  operationId: GET-Retrieve-Print-Job-Details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/print/jobs/{jobId}\n  method: delete\n  operationId: DELETE-Print-Job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vehicles\n  method: post\n  operationId: getVehicleDetailsByRegistrationNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dvla-gov-uk/agentic-access/dvla-gov-uk-agentic-access.yml
summary_line: 12 operations · 8 acting
tags:
- Company
- Government
- United Kingdom
- Vehicles
- Driving Licences
- Transportation
- Public Sector
---
