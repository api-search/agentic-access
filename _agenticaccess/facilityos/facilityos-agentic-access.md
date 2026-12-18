---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 28
api_specs:
- filename: facilityos-assethistory-api-openapi.yml
  format: yaml
  label: FacilityOS Asset History API
  slug: facilityos-assethistory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-assethistory-api-openapi.yml
- filename: facilityos-assets-api-openapi.yml
  format: yaml
  label: FacilityOS Assets API
  slug: facilityos-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-assets-api-openapi.yml
- filename: facilityos-keynius-api-openapi.yml
  format: yaml
  label: FacilityOS Keynius API
  slug: facilityos-keynius-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-keynius-api-openapi.yml
- filename: facilityos-log-api-openapi.yml
  format: yaml
  label: FacilityOS Log API
  slug: facilityos-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-log-api-openapi.yml
- filename: facilityos-loqit-api-openapi.yml
  format: yaml
  label: FacilityOS Lo Qit API
  slug: facilityos-loqit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-loqit-api-openapi.yml
- filename: facilityos-luxerone-api-openapi.yml
  format: yaml
  label: FacilityOS Luxer One API
  slug: facilityos-luxerone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-luxerone-api-openapi.yml
- filename: facilityos-mypup-api-openapi.yml
  format: yaml
  label: FacilityOS My Pup API
  slug: facilityos-mypup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-mypup-api-openapi.yml
- filename: facilityos-organization-api-openapi.yml
  format: yaml
  label: FacilityOS Organization API
  slug: facilityos-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-organization-api-openapi.yml
- filename: facilityos-preferences-api-openapi.yml
  format: yaml
  label: FacilityOS Preferences API
  slug: facilityos-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-preferences-api-openapi.yml
- filename: facilityos-profiles-api-openapi.yml
  format: yaml
  label: FacilityOS Profiles API
  slug: facilityos-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-profiles-api-openapi.yml
- filename: facilityos-quadientcr-api-openapi.yml
  format: yaml
  label: FacilityOS Quadient Cr API
  slug: facilityos-quadientcr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-quadientcr-api-openapi.yml
- filename: facilityos-recipients-api-openapi.yml
  format: yaml
  label: FacilityOS Recipients API
  slug: facilityos-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-recipients-api-openapi.yml
- filename: facilityos-reports-api-openapi.yml
  format: yaml
  label: FacilityOS Reports API
  slug: facilityos-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-reports-api-openapi.yml
- filename: facilityos-requests-api-openapi.yml
  format: yaml
  label: FacilityOS Requests API
  slug: facilityos-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-requests-api-openapi.yml
- filename: facilityos-statuses-api-openapi.yml
  format: yaml
  label: FacilityOS Statuses API
  slug: facilityos-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-statuses-api-openapi.yml
- filename: facilityos-tz-api-openapi.yml
  format: yaml
  label: FacilityOS TZ API
  slug: facilityos-tz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-tz-api-openapi.yml
- filename: facilityos-utilities-api-openapi.yml
  format: yaml
  label: FacilityOS Utilities API
  slug: facilityos-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-utilities-api-openapi.yml
- filename: facilityos-variables-api-openapi.yml
  format: yaml
  label: FacilityOS Variables API
  slug: facilityos-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-variables-api-openapi.yml
- filename: facilityos-cost-centers-api-openapi.yml
  format: yaml
  label: FacilityOS Cost Centers API
  slug: facilityos-cost-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-cost-centers-api-openapi.yml
- filename: facilityos-health-check-api-openapi.yml
  format: yaml
  label: FacilityOS Health Check API
  slug: facilityos-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-health-check-api-openapi.yml
- filename: facilityos-purchase-order-api-openapi.yml
  format: yaml
  label: FacilityOS Purchase Order API
  slug: facilityos-purchase-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facilityos/openapi/facilityos-purchase-order-api-openapi.yml
consequence_counts:
  physical: 6
  read: 28
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FacilityOS Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/po/header
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/po/header
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/po/line
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/po/line
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/po/receiptMarkProcessed
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/MyPup/LockerEvent
operation_count: 47
overview: 'FacilityOS exposes 47 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read, 13 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FacilityOS
provider_slug: facilityos
slug: facilityos-agentic-access
source_filename: facilityos-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/facilityos-logisticsos-intra-api-v1-openapi.yml, openapi/facilityos-logisticsos-intra-api-v2-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    connected: 28\n    acting: 19\n  by_consequence:\n    read: 28\n    write: 13\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/AssetHistory/AssetHistory\n  method: get\n  operationId: AssetHistory_AssetHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Assets/GetAttachment/{id}\n  method: get\n  operationId: Assets_GetAttachment\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Assets/Details\n  method: get\n  operationId: Assets_Details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Assets/UserAssets\n  method: get\n  operationId: Assets_UserAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Assets/Assets\n  method: get\n  operationId: Assets_Assets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Assets/UploadAssetFile\n  method: post\n  operationId: Assets_UploadAssetFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/CostCenters/CostCenterList\n  method: get\n  operationId: CostCenters_CostCenterList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/HealthCheck/HealthCheck\n  method: get\n  operationId: HealthCheck_HealthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/HealthCheck/HealthStatus\n  method: get\n  operationId: HealthCheck_HealthStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Log/AuditLogs\n  method: get\n  operationId: Log_AuditLogs\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Log/SecurityLogs\n  method: get\n  operationId: Log_SecurityLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Organization/LocationList\n  method: get\n  operationId: Organization_LocationList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Organization/AddressBook\n  method: get\n  operationId: Organization_AddressBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Preferences/GetLeaveStatus\n  method: get\n  operationId: Preferences_GetLeaveStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Preferences/UpdateLeaveStatus\n  method: put\n  operationId: Preferences_UpdateLeaveStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/Preferences/AssetFwdPreference\n  method: post\n  operationId: Preferences_AssetFwdPreference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/Profiles/ProfileList\n  method: get\n  operationId: Profiles_ProfileList\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/po/receipts\n  method: get\n  operationId: PurchaseOrder_QueryPurchaseOrderReceipts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/po/line\n  method: post\n  operationId: PurchaseOrder_CreatePurchaseOrderLine\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/po/line\n  method: patch\n  operationId: PurchaseOrder_PatchPurchaseOrderLine\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/po/header\n  method: post\n  operationId: PurchaseOrder_CreatePurchaseOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/po/header\n  method: patch\n  operationId: PurchaseOrder_PatchPurchaseOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/v1/po/receiptMarkProcessed\n  method: post\n  operationId: PurchaseOrder_MarkPurchaseOrderReceiptProcessed\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/Recipients/RecipientDetails\n  method: get\n  operationId: Recipients_RecipientDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Recipients/RecipientList\n  method: get\n  operationId: Recipients_RecipientList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Recipients/Recipients\n\
  \  method: post\n  operationId: Recipients_CreateRecipient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/Recipients/Recipients\n  method: patch\n  operationId: Recipients_PatchRecipient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/Reports/Reports\n  method: get\n  operationId: Reports_Reports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Requests/Receipt\n  method: get\n  operationId:\
  \ Requests_Receipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Requests/CreateRequest\n  method: put\n  operationId: Requests_CreateRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/Requests/CancelRequest\n  method: post\n  operationId: Requests_CancelRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/Requests/UpdateRequest\n  method: post\n  operationId: Requests_UpdateRequest\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/Statuses/GetStatuses\n  method: get\n  operationId: Statuses_GetStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tz/api/packages/{packageId}/{kioskId}\n  method: get\n  operationId: TZ_GetPackageDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tz/api/packagestatus\n  method: put\n  operationId: TZ_UpdatePackageStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/Utilities/ServerTime\n  method: get\n  operationId: Utilities_ServerTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Variables/Valuelists\n  method: get\n  operationId: Variables_Valuelists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Variables/HistoryVariables\n  method: get\n  operationId: Variables_HistoryVariables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Variables/RecipientVariables\n  method: get\n  operationId: Variables_RecipientVariables\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Variables/AddressBookVariables\n  method: get\n  operationId: Variables_AddressBookVariables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Variables/ItemVariables\n  method: get\n  operationId: Variables_ItemVariables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/Variables/ValueListValues\n  method: get\n  operationId: Variables_ValueListValues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/Keynius/Webhook\n  method: post\n  operationId: Keynius_Webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/LoQit/Webhook\n  method: post\n  operationId: LoQit_Webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/LuxerOne/PackageRecipientInfo\n  method: post\n  operationId: LuxerOne_PackageRecipientInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/MyPup/LockerEvent\n  method: post\n \
  \ operationId: MyPup_LockerEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/QuadientCr/LockerEvent\n  method: post\n  operationId: QuadientCr_LockerEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/facilityos/agentic-access/facilityos-agentic-access.yml
summary_line: 47 operations · 19 acting
tags:
- Company
- Facility Management
- Visitor Management
- Contractor Management
- Emergency Management
- Workplace Safety
- Security
- Compliance
---
