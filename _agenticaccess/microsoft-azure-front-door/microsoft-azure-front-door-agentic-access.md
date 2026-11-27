---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: microsoft-azure-front-door-checkfrontdoornameavailability-api-openapi.yml
  format: yaml
  label: Azure Front Door Check Front Door Name Availability API
  slug: microsoft-azure-front-door-checkfrontdoornameavailability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-checkfrontdoornameavailability-api-openapi.yml
- filename: microsoft-azure-front-door-checkfrontdoornameavailabilitywithsubscription-api-openapi.yml
  format: yaml
  label: Azure Front Door Check Front Door Name Availability With Subscription API
  slug: microsoft-azure-front-door-checkfrontdoornameavailabilitywithsubscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-checkfrontdoornameavailabilitywithsubscription-api-openapi.yml
- filename: microsoft-azure-front-door-experiments-api-openapi.yml
  format: yaml
  label: Azure Front Door Experiments API
  slug: microsoft-azure-front-door-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-experiments-api-openapi.yml
- filename: microsoft-azure-front-door-frontdoors-api-openapi.yml
  format: yaml
  label: Azure Front Door Front Doors API
  slug: microsoft-azure-front-door-frontdoors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-frontdoors-api-openapi.yml
- filename: microsoft-azure-front-door-networkexperimentprofiles-api-openapi.yml
  format: yaml
  label: Azure Front Door Network Experiment Profiles API
  slug: microsoft-azure-front-door-networkexperimentprofiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-networkexperimentprofiles-api-openapi.yml
- filename: microsoft-azure-front-door-preconfiguredendpoints-api-openapi.yml
  format: yaml
  label: Azure Front Door Preconfigured Endpoints API
  slug: microsoft-azure-front-door-preconfiguredendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-preconfiguredendpoints-api-openapi.yml
- filename: microsoft-azure-front-door-reports-api-openapi.yml
  format: yaml
  label: Azure Front Door Reports API
  slug: microsoft-azure-front-door-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-reports-api-openapi.yml
- filename: microsoft-azure-front-door-webapplicationfirewallmanagedrulesets-api-openapi.yml
  format: yaml
  label: Azure Front Door Web Application Firewall Managed Rule Sets API
  slug: microsoft-azure-front-door-webapplicationfirewallmanagedrulesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-webapplicationfirewallmanagedrulesets-api-openapi.yml
- filename: microsoft-azure-front-door-webapplicationfirewallpolicies-api-openapi.yml
  format: yaml
  label: Azure Front Door Web Application Firewall Policies API
  slug: microsoft-azure-front-door-webapplicationfirewallpolicies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-webapplicationfirewallpolicies-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Azure Front Door Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Azure Front Door exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Azure Front Door
provider_slug: microsoft-azure-front-door
slug: microsoft-azure-front-door-agentic-access
source_filename: microsoft-azure-front-door-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/microsoft-azure-front-door-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /providers/Microsoft.Cdn/operations\n  method: get\n  operationId: listOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/providers/Microsoft.Cdn/profiles\n  method: get\n  operationId: listProfilesBySubscription\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Cdn/profiles\n  method: get\n  operationId: listProfilesByResourceGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Cdn/profiles/{name}\n  method: get\n  operationId: getProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Cdn/profiles/{name}\n  method: put\n  operationId: createOrUpdateProfiles\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Cdn/profiles/{name}\n  method: patch\n  operationId: updateProfiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n- path: /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Cdn/profiles/{name}\n  method: delete\n  operationId: deleteProfiles\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - user_impersonation\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-front-door/agentic-access/microsoft-azure-front-door-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- CDN
- Edge
- Global Routing
- Load Balancing
- WAF
---
