---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 16
api_specs:
- filename: vepathos-com-deliveries-api-openapi.yml
  format: yaml
  label: Vepathos Deliveries API
  slug: vepathos-com-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-deliveries-api-openapi.yml
- filename: vepathos-com-drivers-api-openapi.yml
  format: yaml
  label: Vepathos Drivers API
  slug: vepathos-com-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-drivers-api-openapi.yml
- filename: vepathos-com-fleets-api-openapi.yml
  format: yaml
  label: Vepathos Fleets API
  slug: vepathos-com-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-fleets-api-openapi.yml
- filename: vepathos-com-lots-api-openapi.yml
  format: yaml
  label: Vepathos Lots API
  slug: vepathos-com-lots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-lots-api-openapi.yml
- filename: vepathos-com-milestones-api-openapi.yml
  format: yaml
  label: Vepathos Milestones API
  slug: vepathos-com-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-milestones-api-openapi.yml
- filename: vepathos-com-templates-api-openapi.yml
  format: yaml
  label: Vepathos Templates API
  slug: vepathos-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-templates-api-openapi.yml
- filename: vepathos-com-vehicles-api-openapi.yml
  format: yaml
  label: Vepathos Vehicles API
  slug: vepathos-com-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-vehicles-api-openapi.yml
consequence_counts:
  read: 16
  safety-critical: 4
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Vepathos Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/templates/stop-templates
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/templates/stop-templates/bulk
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/templates/stop-templates/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/templates/stop-templates/{id}
operation_count: 45
overview: 'Vepathos exposes 45 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 25 write, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vepathos
provider_slug: vepathos-com
slug: vepathos-com-agentic-access
source_filename: vepathos-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vepathos-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 16\n    acting: 29\n  by_consequence:\n    read: 16\n    write: 25\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /vehicles\n  method: get\n  operationId: vehicles_get_vehicles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles\n  method: post\n  operationId: vehicles_post_vehicles_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vehicles/{id}\n  method: get\n  operationId: vehicles_id_get_vehicles__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/{id}\n  method: patch\n  operationId: vehicles_id_patch_vehicles__id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vehicles/{id}\n  method: delete\n  operationId: vehicles_id_delete_vehicles__id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fleets\n  method: get\n  operationId: fleets_get_fleets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fleets\n  method: post\n  operationId: fleets_post_fleets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fleets/{id}\n  method: get\n  operationId: fleets_id_get_fleets__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fleets/{id}\n  method: patch\n  operationId: fleets_id_patch_fleets__id__patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fleets/{id}\n  method: delete\n  operationId: fleets_id_delete_fleets__id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drivers\n  method: get\n  operationId: fleets_get_drivers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drivers\n  method: post\n  operationId: drivers_post_drivers_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drivers/{id}\n  method: get\n  operationId: drivers_id_get_drivers__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drivers/{id}\n  method: patch\n  operationId: drivers_id_patch_drivers__id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drivers/{id}\n  method: delete\n  operationId: drivers_id_delete_drivers__id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /milestones\n  method: get\n  operationId: milestones_get_milestones_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /milestones\n  method: post\n  operationId: milestones_post_milestones_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /milestones/{id}\n  method: get\n  operationId: milestones_id_get_milestones__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /milestones/{id}\n  method: patch\n  operationId: milestones_id_patch_milestones__id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /milestones/{id}\n  method: delete\n  operationId: milestones_id_delete_milestones__id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deliveries\n  method: get\n  operationId: deliveries_get_deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /deliveries\n  method: post\n  operationId: deliveries_post_deliveries_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deliveries/bulk\n  method: post\n  operationId: deliveries_bulk_post_deliveries_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deliveries/{id}\n  method: get\n  operationId: deliveries_id_get_deliveries__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deliveries/{id}\n\
  \  method: patch\n  operationId: deliveries_id_patch_deliveries__id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deliveries/{id}\n  method: delete\n  operationId: deliveries_id_delete_deliveries__id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lots\n  method: get\n  operationId: delivery_lots_get_lots_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lots\n  method: post\n  operationId: delivery_lots_post_lots_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lots/{id}\n  method: get\n  operationId: delivery_lots_id_get_lots__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lots/{id}\n  method: patch\n  operationId: delivery_lots_id_patch_lots__id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lots/{id}\n  method: delete\n  operationId: delivery_lots_id_delete_lots__id__delete\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lots/{id}/plan\n  method: post\n  operationId: delivery_lots_id_plan_post_lots__id__plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lots/{id}/plan\n  method: get\n  operationId: delivery_lots_id_plan_get_lots__id__plan_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lots/{id}/plan\n  method: patch\n  operationId: delivery_lots_id_plan_patch_lots__id__plan_patch\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lots/{id}/plan/status\n  method: get\n  operationId: delivery_lots_id_plan_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/templates/package-templates\n  method: get\n  operationId: templates_package_templates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/templates/package-templates\n  method: post\n  operationId: templates_package_templates_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/templates/package-templates/{id}\n  method: patch\n  operationId: templates_package_templates_id_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/templates/package-templates/{id}\n  method: delete\n  operationId: templates_package_templates_id_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/templates/package-templates/bulk\n  method: post\n  operationId:\
  \ templates_package_templates_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/templates/stop-templates\n  method: get\n  operationId: templates_stop_templates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/templates/stop-templates\n  method: post\n  operationId: templates_stop_templates_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/templates/stop-templates/{id}\n\
  \  method: patch\n  operationId: templates_stop_templates_id_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/templates/stop-templates/{id}\n  method: delete\n  operationId: templates_stop_templates_id_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/templates/stop-templates/bulk\n  method: post\n  operationId: templates_stop_templates_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vepathos-com/agentic-access/vepathos-com-agentic-access.yml
summary_line: 45 operations · 29 acting · 4 human-in-the-loop
tags:
- Company
- Logistics
- Route Optimization
- Delivery
- Software-as-a-Service
---
