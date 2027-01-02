---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 14
api_specs:
- filename: trustrace-company-settings-api-openapi.yml
  format: yaml
  label: TrusTrace Company Settings API
  slug: trustrace-company-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-company-settings-api-openapi.yml
- filename: trustrace-custom-risk-entities-api-openapi.yml
  format: yaml
  label: TrusTrace Custom Risk Entities API
  slug: trustrace-custom-risk-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-custom-risk-entities-api-openapi.yml
- filename: trustrace-data-collection-requests-api-openapi.yml
  format: yaml
  label: TrusTrace Data Collection Requests API
  slug: trustrace-data-collection-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-data-collection-requests-api-openapi.yml
- filename: trustrace-facilities-api-openapi.yml
  format: yaml
  label: TrusTrace Facilities API
  slug: trustrace-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-facilities-api-openapi.yml
- filename: trustrace-get-api-key-info-api-openapi.yml
  format: yaml
  label: TrusTrace Get Api Key Info API
  slug: trustrace-get-api-key-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-get-api-key-info-api-openapi.yml
- filename: trustrace-health-api-openapi.yml
  format: yaml
  label: TrusTrace Health API
  slug: trustrace-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-health-api-openapi.yml
- filename: trustrace-managed-facilities-api-openapi.yml
  format: yaml
  label: TrusTrace Managed Facilities API
  slug: trustrace-managed-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-managed-facilities-api-openapi.yml
- filename: trustrace-materials-api-openapi.yml
  format: yaml
  label: TrusTrace Materials API
  slug: trustrace-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-materials-api-openapi.yml
- filename: trustrace-metadata-api-openapi.yml
  format: yaml
  label: TrusTrace Metadata API
  slug: trustrace-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-metadata-api-openapi.yml
- filename: trustrace-purchase-orders-api-openapi.yml
  format: yaml
  label: TrusTrace Purchase Orders API
  slug: trustrace-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-purchase-orders-api-openapi.yml
- filename: trustrace-styles-api-openapi.yml
  format: yaml
  label: TrusTrace Styles API
  slug: trustrace-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-styles-api-openapi.yml
- filename: trustrace-supplier-facilities-api-openapi.yml
  format: yaml
  label: TrusTrace Supplier Facilities API
  slug: trustrace-supplier-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-supplier-facilities-api-openapi.yml
- filename: trustrace-suppliers-api-openapi.yml
  format: yaml
  label: TrusTrace Suppliers API
  slug: trustrace-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-suppliers-api-openapi.yml
- filename: trustrace-users-api-openapi.yml
  format: yaml
  label: TrusTrace Users API
  slug: trustrace-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustrace/openapi/trustrace-users-api-openapi.yml
consequence_counts:
  physical: 2
  read: 14
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TrusTrace Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /purchase-orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /purchase-orders/{purchaseOrder-number}
operation_count: 35
overview: 'TrusTrace exposes 35 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 19 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TrusTrace
provider_slug: trustrace
slug: trustrace-agentic-access
source_filename: trustrace-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/trustrace-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 14\n    acting: 21\n  by_consequence:\n    read: 14\n    write: 19\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: HealthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/config\n  method: get\n  operationId: GetConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}\n  method:\
  \ get\n  operationId: GetUserByUserId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}\n  method: put\n  operationId: Update an exisiting User\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/getUser\n  method: get\n  operationId: GetUserByExternalUserId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: post\n  operationId: Create a new User\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}/activate\n  method: patch\n  operationId: ActivateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}/deactivate\n  method: patch\n  operationId: DeactivateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /suppliers/{supplier-uid}\n  method: get\n  operationId: GetSupplierById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /suppliers/{supplier-uid}\n  method: put\n  operationId: Update supplier information\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /suppliers\n  method: post\n  operationId: Create a new supplier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /materials/{material-uid}\n  method: get\n  operationId: GetMaterialByReferenceId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /materials/{material-uid}\n  method: put\n  operationId: Update an exisiting Material\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /materials\n  method: post\n  operationId: Create a new Material\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /styles/{style-uid}\n  method: get\n  operationId: GetStyleById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /styles/{style-uid}\n  method: put\n  operationId:\
  \ Update an exisiting style\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /styles\n  method: post\n  operationId: Create a new style\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility-uid}\n  method: get\n  operationId: GetFacilityByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/{facility-uid}\n  method: put\n  operationId: Update an exisiting facility\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities\n  method: post\n  operationId: Create a new Facility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/supplier-ref/{facility-uid}\n  method: put\n  operationId: UpdateFacilityBySupplierRef\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /managed-facilities/{facility-uid}\n  method: get\n  operationId: GetManagedFacilityByUid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /managed-facilities/{facility-uid}\n  method: put\n  operationId: UpdateManagedFacility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /managed-facilities\n  method: post\n  operationId: CreateManagedFacility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /purchase-orders/{purchaseOrder-number}\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /purchase-orders/{purchaseOrder-number}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /purchase-orders\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metadata/customfields/{entity}\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company-settings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get-api-key-info\n  method: get\n  operationId: getApiKeyInfoByApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-collection/request/get-payload\n  method: post\n  operationId: transformConfigTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-collection/request\n  method: post\n  operationId: LaunchDataCollectionRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /risk/custom-entities/get-entity\n  method: post\n  operationId: getRiskCustomEntityByEntityNameAndEntityType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /risk/custom-entities\n  method: post\n  operationId: createRiskCustomEntities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /risk/custom-entities\n  method: put\n  operationId: updateRiskCustomEntities\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/trustrace/agentic-access/trustrace-agentic-access.yml
summary_line: 35 operations · 21 acting
tags:
- Company
- Supply Chain
- Traceability
- Compliance
- Sustainability
- Responsible Sourcing
- Risk Management
- Software-as-a-Service
---
