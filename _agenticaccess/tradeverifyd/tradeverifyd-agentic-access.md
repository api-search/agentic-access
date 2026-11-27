---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 44
api_specs:
- filename: tradeverifyd-documents-api-openapi.yml
  format: yaml
  label: Tradeverifyd Documents API
  slug: tradeverifyd-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-documents-api-openapi.yml
- filename: tradeverifyd-entity-api-openapi.yml
  format: yaml
  label: Tradeverifyd Entity API
  slug: tradeverifyd-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-entity-api-openapi.yml
- filename: tradeverifyd-flags-api-openapi.yml
  format: yaml
  label: Tradeverifyd Flags API
  slug: tradeverifyd-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-flags-api-openapi.yml
- filename: tradeverifyd-organizations-api-openapi.yml
  format: yaml
  label: Tradeverifyd Organizations API
  slug: tradeverifyd-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-organizations-api-openapi.yml
- filename: tradeverifyd-relationships-api-openapi.yml
  format: yaml
  label: Tradeverifyd Relationships API
  slug: tradeverifyd-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-relationships-api-openapi.yml
- filename: tradeverifyd-reports-api-openapi.yml
  format: yaml
  label: Tradeverifyd Reports API
  slug: tradeverifyd-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-reports-api-openapi.yml
- filename: tradeverifyd-risk-events-api-openapi.yml
  format: yaml
  label: Tradeverifyd Risk Events API
  slug: tradeverifyd-risk-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-risk-events-api-openapi.yml
- filename: tradeverifyd-scitt-reference-apis-api-openapi.yml
  format: yaml
  label: Tradeverifyd SCITT Reference APIs API
  slug: tradeverifyd-scitt-reference-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-scitt-reference-apis-api-openapi.yml
- filename: tradeverifyd-shipments-api-openapi.yml
  format: yaml
  label: Tradeverifyd Shipments API
  slug: tradeverifyd-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-shipments-api-openapi.yml
- filename: tradeverifyd-system-api-openapi.yml
  format: yaml
  label: Tradeverifyd System API
  slug: tradeverifyd-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-system-api-openapi.yml
- filename: tradeverifyd-transparency-log-api-openapi.yml
  format: yaml
  label: Tradeverifyd Transparency Log API
  slug: tradeverifyd-transparency-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-transparency-log-api-openapi.yml
- filename: tradeverifyd-us-customs-api-openapi.yml
  format: yaml
  label: Tradeverifyd US Customs API
  slug: tradeverifyd-us-customs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-us-customs-api-openapi.yml
- filename: tradeverifyd-verifiable-credentials-api-openapi.yml
  format: yaml
  label: Tradeverifyd Verifiable Credentials API
  slug: tradeverifyd-verifiable-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-verifiable-credentials-api-openapi.yml
consequence_counts:
  physical: 4
  read: 44
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tradeverifyd Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/shipment/sirs/{sir_id}/status
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/shipment/{shipment_id}/upload
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/shipments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/shipments/{shipment_id}
operation_count: 56
overview: 'Tradeverifyd exposes 56 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read, 8 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tradeverifyd
provider_slug: tradeverifyd
slug: tradeverifyd-agentic-access
source_filename: tradeverifyd-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/tradeverifyd-documents-api-openapi.yml, openapi/tradeverifyd-entity-api-openapi.yml,\n  openapi/tradeverifyd-flags-api-openapi.yml, openapi/tradeverifyd-organizations-api-openapi.yml,\n  openapi/tradeverifyd-relationships-api-openapi.yml, openapi/tradeverifyd-reports-api-openapi.yml,\n  openapi/tradeverifyd-risk-events-api-openapi.yml, openapi/tradeverifyd-scitt-reference-apis-api-openapi.yml,\n  openapi/tradeverifyd-shipments-api-openapi.yml, openapi/tradeverifyd-system-api-openapi.yml,\n  openapi/tradeverifyd-transparency-log-api-openapi.yml, openapi/tradeverifyd-us-customs-api-openapi.yml,\n  openapi/tradeverifyd-verifiable-credentials-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n\
  \  operations: 56\n  by_action_class:\n    acting: 12\n    connected: 44\n  by_consequence:\n    write: 8\n    read: 44\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/file/upload\n  method: post\n  operationId: upload_file_file_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search/entities\n  method: get\n  operationId: search_entities_search_entities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resolve/entity\n  method: get\n  operationId: resolve_entity_resolve_entity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/entities/by-flag-type/{flag_type_id}\n  method: get\n  operationId: get_entities_by_flag_type_entities_by_flag_type__flag_type_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{entity_id}\n  method: get\n  operationId: get_entity_entities__entity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{entity_id}/risk_events\n  method: get\n  operationId: get_entity_risk_events_entities__entity_id__risk_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{entity_id}/verification\n  method: get\n  operationId: get_entity_verification_details_entities__entity_id__verification_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{identifier_type}/{identifier_value}/verification\n  method: get\n  operationId: get_entity_verification_details_by_identifier_entities__identifier_type___identifier_value__verification_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{entity_id}/graph\n  method: get\n  operationId: get_entity_graph_entities__entity_id__graph_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{entity_id}/graph/flagged_relationships\n  method: get\n  operationId: get_entity_graph_flagged_relationships_entities__entity_id__graph_flagged_relationships_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flags/upload\n  method: post\n  operationId: upload_bulk_staged_flags_external_flags_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flags/update/{flag_id}\n  method: put\n  operationId: update_flag_flags_update__flag_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flags/types\n  method: get\n  operationId: get_flags_types_flags_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flags\n  method: get\n  operationId: get_flags_flags_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/organizational-units\n  method: get\n  operationId: get_organizational_units_organizations_organizational_units_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/relationship-types\n  method: get\n  operationId: get_relationship_types_detailed_relationship_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/relationship-type-categories\n  method: get\n  operationId: get_relationship_type_categories_relationship_type_categories_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/relationships/types\n  method: get\n  operationId: get_relationship_types_relationships_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{report_id}/status\n  method: get\n  operationId: Get_Report_Status_reports__report_id__status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports\n  method: post\n  operationId: Create_Report_Request_reports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/reports/{report_id}\n  method: get\n  operationId: Get_Report_Details_reports__report_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{report_id}/content\n  method: get\n  operationId: Get_Report_Contents_reports__report_id__content_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk_events/{event_id}\n  method: get\n  operationId: get_event_risk_events__event_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk_events\n  method: get\n  operationId: get_risk_events_risk_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /.well-known/scitt-configuration\n  method: get\n  operationId: getWellKnownScittConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/scitt-keys\n  method: get\n  operationId: getWellKnownScittKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entries\n  method: post\n  operationId: postEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entries/{entry_id}\n  method: get\n  operationId: getEntriesByEntryId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shipments\n  method: get\n  operationId: get_shipments_shipments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shipments\n  method: post\n  operationId: create_shipment_shipments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/shipments/{shipment_id}\n  method: get\n  operationId: get_shipment_by_id_shipments__shipment_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shipments/{shipment_id}\n\
  \  method: put\n  operationId: update_shipment_shipments__shipment_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/shipment/{shipment_id}/sirs\n  method: get\n  operationId: get_shipment_sirs_shipment__shipment_id__sirs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shipment/sirs/{sir_id}\n  method: get\n  operationId: get_shipment_sir_shipment_sirs__sir_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shipment/sirs/{sir_id}/suggested_contact_info\n  method:\
  \ get\n  operationId: get_shipment_sir_contact_info_shipment_sirs__sir_id__suggested_contact_info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shipment/sirs/{sir_id}/status\n  method: post\n  operationId: update_shipment_sir_status_shipment_sirs__sir_id__status_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/shipment/{shipment_id}/upload\n  method: post\n  operationId: upload_shipment_file_shipment__shipment_id__upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n \
  \     exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/shipments/{shipment_id}/cbps\n  method: get\n  operationId: get_cbp_requests_for_shipment_shipments__shipment_id__cbps_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shipments/{shipment_id}/cbps/{vc_id}\n  method: get\n  operationId: get_cbp_requests_for_shipment_and_vc_shipments__shipment_id__cbps__vc_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: getV1OpenapiJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkpoint\n\
  \  method: get\n  operationId: getCheckpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tile/{level}/{index}\n  method: get\n  operationId: getTileByLevelByIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tile/entries/{index}\n  method: get\n  operationId: getTileEntriesByIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statements\n  method: get\n  operationId: getStatements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statements\n  method: post\n  operationId: postStatements\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /statements/{entry_id}/receipt\n  method: get\n  operationId: getStatementsByEntryIdReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/us_customs/submit_presentation\n  method: post\n  operationId: submit_verifiable_presentation_us_customs_submit_presentation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/issue\n  method: post\n  operationId: issue_vc_credentials_issue_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/list\n  method: get\n  operationId: get_organization_verifiable_credentials_credentials_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/list/shipment/{shipment_id}\n  method: get\n  operationId: get_shipment_verifiable_credentials_credentials_list_shipment__shipment_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/details/{verifiable_credential_id}\n  method: get\n  operationId: get_organization_verifiable_credential_details_credentials_details__verifiable_credential_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/details/{verifiable_credential_id}/pdf\n  method: get\n  operationId: get_organization_verifiable_credential_details_pdf_credentials_details__verifiable_credential_id__pdf_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/validation/{verifiable_credential_id}\n  method: get\n  operationId: get_vc_validation_credentials_validation__verifiable_credential_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/document/validation/{document_path}\n  method: get\n  operationId: get_document_validation_credentials_document_validation__document_path__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/schemas\n  method: get\n  operationId: get_schemas_credentials_schemas_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/schemas/{schema_name}\n  method: get\n  operationId: get_schema_by_name_credentials_schemas__schema_name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tradeverifyd/agentic-access/tradeverifyd-agentic-access.yml
summary_line: 56 operations · 12 acting
tags:
- Supply Chain
- Trade Compliance
- Risk Management
- Verifiable Credentials
- Customs
- Entity Resolution
- Logistics
---
