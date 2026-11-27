---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 30
api_specs:
- filename: 1factory-customers-api-openapi.yml
  format: yaml
  label: 1Factory Customers API
  slug: 1factory-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1factory/openapi/1factory-customers-api-openapi.yml
- filename: 1factory-manufacturing-api-openapi.yml
  format: yaml
  label: 1Factory Manufacturing API
  slug: 1factory-manufacturing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1factory/openapi/1factory-manufacturing-api-openapi.yml
- filename: 1factory-part-master-api-openapi.yml
  format: yaml
  label: 1Factory Part Master API
  slug: 1factory-part-master-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1factory/openapi/1factory-part-master-api-openapi.yml
- filename: 1factory-qms-api-openapi.yml
  format: yaml
  label: 1Factory QMS API
  slug: 1factory-qms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1factory/openapi/1factory-qms-api-openapi.yml
- filename: 1factory-receiving-api-openapi.yml
  format: yaml
  label: 1Factory Receiving API
  slug: 1factory-receiving-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1factory/openapi/1factory-receiving-api-openapi.yml
- filename: 1factory-suppliers-api-openapi.yml
  format: yaml
  label: 1Factory Suppliers API
  slug: 1factory-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1factory/openapi/1factory-suppliers-api-openapi.yml
- filename: 1factory-work-orders-api-openapi.yml
  format: yaml
  label: 1Factory Work Orders API
  slug: 1factory-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1factory/openapi/1factory-work-orders-api-openapi.yml
consequence_counts:
  physical: 2
  read: 30
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 1Factory Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /mfg/workOrderList
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /rec/workOrderList
operation_count: 38
overview: '1Factory exposes 38 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 6 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 1Factory
provider_slug: 1factory
slug: 1factory-agentic-access
source_filename: 1factory-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/1factory-customers-api-openapi.yml, openapi/1factory-manufacturing-api-openapi.yml,\n  openapi/1factory-part-master-api-openapi.yml, openapi/1factory-qms-api-openapi.yml, openapi/1factory-receiving-api-openapi.yml,\n  openapi/1factory-suppliers-api-openapi.yml, openapi/1factory-work-orders-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    connected: 30\n    acting: 8\n  by_consequence:\n    read: 30\n    write: 6\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /cus/plans\n  method: get\n  operationId: getCusPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /cus/plans/{plan_id}\n  method: get\n  operationId: getCusPlansByPlanId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cus/inspections\n  method: get\n  operationId: getCusInspections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cus/inspections/{inspection_id}\n  method: get\n  operationId: getCusInspectionsByInspectionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cus/fais\n  method: get\n  operationId: getCusFais\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cus/fais/{inspection_id}\n  method: get\n  operationId:\
  \ getCusFaisByInspectionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mfg/plans\n  method: get\n  operationId: getMfgPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mfg/plans/{plan_id}\n  method: get\n  operationId: getMfgPlansByPlanId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mfg/inspections\n  method: get\n  operationId: getMfgInspections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mfg/inspections\n  method: post\n  operationId: postMfgInspections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mfg/inspections/{inspection_id}\n  method: get\n  operationId: getMfgInspectionsByInspectionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mfg/fais\n  method: get\n  operationId: getMfgFais\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mfg/fais\n  method: post\n  operationId: postMfgFais\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mfg/fais/{inspection_id}\n\
  \  method: get\n  operationId: getMfgFaisByInspectionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partMasters\n  method: put\n  operationId: putPartMasters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partMasters\n  method: get\n  operationId: getPartMasters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partMasters/assemblies\n  method: put\n  operationId: putPartMastersAssemblies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /qms/ncrs\n  method: get\n  operationId: getQmsNcrs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /qms/capas\n  method: get\n  operationId: getQmsCapas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /qms/complaints\n  method: get\n  operationId: getQmsComplaints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rec/plans\n  method: get\n  operationId: getRecPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rec/plans/{plan_id}\n\
  \  method: get\n  operationId: getRecPlansByPlanId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rec/inspections\n  method: get\n  operationId: getRecInspections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rec/inspections\n  method: post\n  operationId: postRecInspections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rec/inspections/{inspection_id}\n  method: get\n  operationId: getRecInspectionsByInspectionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /rec/fais\n  method: get\n  operationId: getRecFais\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rec/fais\n  method: post\n  operationId: postRecFais\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rec/fais/{inspection_id}\n  method: get\n  operationId: getRecFaisByInspectionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sup\n  method: get\n  operationId: getSup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /sup/{supplier_id}\n  method: get\n  operationId: getSupBySupplierId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sup/plans\n  method: get\n  operationId: getSupPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sup/plans/{plan_id}\n  method: get\n  operationId: getSupPlansByPlanId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sup/inspections\n  method: get\n  operationId: getSupInspections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sup/inspections/{inspection_id}\n  method: get\n  operationId: getSupInspectionsByInspectionId\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sup/fais\n  method: get\n  operationId: getSupFais\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sup/fais/{inspection_id}\n  method: get\n  operationId: getSupFaisByInspectionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mfg/workOrderList\n  method: put\n  operationId: putMfgWorkOrderList\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rec/workOrderList\n\
  \  method: put\n  operationId: putRecWorkOrderList\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/1factory/agentic-access/1factory-agentic-access.yml
summary_line: 38 operations · 8 acting
tags:
- Analytics
- Data Collection
- Manufacturing
- Monitoring
- Quality
---
