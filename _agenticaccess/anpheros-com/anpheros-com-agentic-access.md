---
acting_count: 57
action_class_counts:
  acting: 57
  connected: 91
api_specs:
- filename: anpheros-com-access-requests-api-openapi.yml
  format: yaml
  label: anpheros-com Access requests API
  slug: anpheros-com-access-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anpheros-com/openapi/anpheros-com-access-requests-api-openapi.yml
- filename: anpheros-com-admin-api-openapi.yml
  format: yaml
  label: anpheros-com Admin API
  slug: anpheros-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anpheros-com/openapi/anpheros-com-admin-api-openapi.yml
- filename: anpheros-com-anpheros-search-api-openapi.yml
  format: yaml
  label: anpheros-com Anpheros Search API
  slug: anpheros-com-anpheros-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anpheros-com/openapi/anpheros-com-anpheros-search-api-openapi.yml
- filename: anpheros-com-fhir-r4-api-openapi.yml
  format: yaml
  label: anpheros-com FHIR R4 API
  slug: anpheros-com-fhir-r4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anpheros-com/openapi/anpheros-com-fhir-r4-api-openapi.yml
- filename: anpheros-com-icd-10-to-icd-11-api-openapi.yml
  format: yaml
  label: anpheros-com ICD-10 to ICD-11 API
  slug: anpheros-com-icd-10-to-icd-11-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anpheros-com/openapi/anpheros-com-icd-10-to-icd-11-api-openapi.yml
- filename: anpheros-com-oauth-api-openapi.yml
  format: yaml
  label: anpheros-com OAuth API
  slug: anpheros-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anpheros-com/openapi/anpheros-com-oauth-api-openapi.yml
- filename: anpheros-com-patient-me-api-openapi.yml
  format: yaml
  label: anpheros-com Patient (me) API
  slug: anpheros-com-patient-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anpheros-com/openapi/anpheros-com-patient-me-api-openapi.yml
- filename: anpheros-com-rest-v1-api-openapi.yml
  format: yaml
  label: anpheros-com REST v1 API
  slug: anpheros-com-rest-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anpheros-com/openapi/anpheros-com-rest-v1-api-openapi.yml
- filename: anpheros-com-smart-health-links-api-openapi.yml
  format: yaml
  label: anpheros-com SMART Health Links API
  slug: anpheros-com-smart-health-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anpheros-com/openapi/anpheros-com-smart-health-links-api-openapi.yml
- filename: anpheros-com-webhooks-api-openapi.yml
  format: yaml
  label: anpheros-com Webhooks API
  slug: anpheros-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anpheros-com/openapi/anpheros-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 5
  read: 91
  safety-critical: 8
  write: 44
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 8
kind: agentic-access
layout: agentic-access
method: generated
name: anpheros-com Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/applications/{application_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/projects/{project_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/projects/{project_id}/sandbox/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /me/patients/{patient_id}/grants/{grant_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /me/patients/{patient_id}/shl/{link_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/webhooks/{endpoint_id}/rotate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/webhooks/{endpoint_id}/deliveries/{delivery_id}/redeliver
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/webhooks/{endpoint_id}/ping
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/{endpoint_id}/deliveries/redeliver-exhausted
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/{endpoint_id}/deliveries/{delivery_id}/redeliver
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/{endpoint_id}/ping
operation_count: 148
overview: 'anpheros-com exposes 148 API operations that an AI agent could call, of which 57 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 91 read, 44 write, 5 physical, and 8 safety-critical.


  8 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: anpheros-com
provider_slug: anpheros-com
slug: anpheros-com-agentic-access
source_filename: anpheros-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/anpheros-com-access-requests-api-openapi.yml, openapi/anpheros-com-admin-api-openapi.yml,\n  openapi/anpheros-com-anpheros-search-api-openapi.yml, openapi/anpheros-com-fhir-r4-api-openapi.yml,\n  openapi/anpheros-com-icd-10-to-icd-11-api-openapi.yml, openapi/anpheros-com-oauth-api-openapi.yml,\n  openapi/anpheros-com-patient-me-api-openapi.yml, openapi/anpheros-com-rest-v1-api-openapi.yml,\n  openapi/anpheros-com-smart-health-links-api-openapi.yml, openapi/anpheros-com-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 148\n  by_action_class:\n    acting: 57\n    connected: 91\n  by_consequence:\n    write: 44\n    read: 91\n    safety-critical: 8\n    physical:\
  \ 5\n  human_in_the_loop_required: 8\noperations:\n- path: /oauth/bc-authorize\n  method: post\n  operationId: bc_authorize_oauth_bc_authorize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/organizations\n  method: post\n  operationId: create_organization_admin_organizations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/organizations\n  method: get\n  operationId: list_organizations_admin_organizations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/organizations/{org_id}\n  method: get\n  operationId: read_organization_admin_organizations__org_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/organizations/{org_id}/sso\n  method: put\n  operationId: set_sso_admin_organizations__org_id__sso_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/sso/discover\n  method: get\n  operationId: sso_discover_admin_sso_discover_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/organizations/{org_id}/verify\n\
  \  method: post\n  operationId: verify_organization_admin_organizations__org_id__verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/organizations/{org_id}/projects\n  method: post\n  operationId: create_project_admin_organizations__org_id__projects_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/organizations/{org_id}/projects\n  method: get\n  operationId: list_projects_admin_organizations__org_id__projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/projects/{project_id}\n  method: get\n  operationId: read_project_admin_projects__project_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/projects/{project_id}\n  method: delete\n  operationId: delete_project_admin_projects__project_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/projects/{project_id}/keys\n  method: post\n  operationId: create_key_admin_projects__project_id__keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/projects/{project_id}/keys\n  method: get\n  operationId: list_keys_admin_projects__project_id__keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/keys/{key_id}\n  method: delete\n  operationId: revoke_key_admin_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/projects/{project_id}/applications\n  method: post\n  operationId: create_application_admin_projects__project_id__applications_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/projects/{project_id}/applications\n  method: get\n  operationId: list_applications_admin_projects__project_id__applications_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/applications/{application_id}/branding\n  method: put\n  operationId: set_branding_admin_applications__application_id__branding_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/applications/{application_id}/trust\n\
  \  method: post\n  operationId: trust_application_admin_applications__application_id__trust_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/applications/{application_id}\n  method: delete\n  operationId: disable_application_admin_applications__application_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/projects/{project_id}/logs\n  method: get\n  operationId: project_logs_admin_projects__project_id__logs_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/projects/{project_id}/usage\n  method: get\n  operationId: project_usage_admin_projects__project_id__usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/config\n  method: get\n  operationId: dashboard_config_admin_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/projects/{project_id}/webhooks\n  method: get\n  operationId: admin_list_webhooks_admin_projects__project_id__webhooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/projects/{project_id}/webhooks\n  method: post\n  operationId: admin_create_webhook_admin_projects__project_id__webhooks_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/webhooks/{endpoint_id}\n  method: patch\n  operationId: admin_update_webhook_admin_webhooks__endpoint_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/webhooks/{endpoint_id}\n  method: delete\n  operationId: admin_delete_webhook_admin_webhooks__endpoint_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/webhooks/{endpoint_id}/rotate\n  method: post\n  operationId: admin_rotate_webhook_admin_webhooks__endpoint_id__rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/webhooks/{endpoint_id}/ping\n  method: post\n  operationId: admin_ping_webhook_admin_webhooks__endpoint_id__ping_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/webhooks/{endpoint_id}/deliveries\n\
  \  method: get\n  operationId: admin_webhook_deliveries_admin_webhooks__endpoint_id__deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/webhooks/{endpoint_id}/deliveries/{delivery_id}/redeliver\n  method: post\n  operationId: admin_redeliver_admin_webhooks__endpoint_id__deliveries__delivery_id__redeliver_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/projects/{project_id}/patients\n  method: get\n  operationId: admin_sandbox_patients_admin_projects__project_id__patients_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/projects/{project_id}/sandbox\n  method: get\n  operationId: sandbox_status_admin_projects__project_id__sandbox_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/projects/{project_id}/sandbox/reset\n  method: post\n  operationId: sandbox_reset_admin_projects__project_id__sandbox_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/sandbox/quickstart\n  method: post\n  operationId: sandbox_quickstart_admin_sandbox_quickstart_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/projects/{project_id}/consents\n  method: get\n  operationId: project_consents_admin_projects__project_id__consents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/projects/{project_id}/patients/{patient_id}/record\n  method: get\n  operationId: project_patient_record_admin_projects__project_id__patients__patient_id__record_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: health_search_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n\
  \    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/rare\n  method: get\n  operationId: search_rare_v1_search_rare_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/popular\n  method: get\n  operationId: search_popular_v1_search_popular_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/{concept_id}\n  method: get\n  operationId: health_term_v1_search__concept_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/terminology/conditions\n  method: get\n  operationId: condition_terms_v1_terminology_conditions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/terminology/conditions/{concept_id}\n  method: get\n  operationId: condition_term_v1_terminology_conditions__concept_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n\
  \    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/terminology/treatments\n  method: get\n  operationId: treatment_terms_v1_terminology_treatments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/terminology/treatments/{concept_id}\n  method: get\n  operationId: treatment_term_v1_terminology_treatments__concept_id__get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/metadata\n  method: get\n  operationId: metadata_fhir_R4_metadata_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/CodeSystem/$lookup\n  method: get\n  operationId: codesystem_lookup_fhir_R4_CodeSystem__lookup_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n\
  \    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/ConceptMap/$translate\n  method: get\n  operationId: conceptmap_translate_fhir_R4_ConceptMap__translate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/ValueSet/$expand\n  method: get\n  operationId: valueset_expand_by_url_fhir_R4_ValueSet__expand_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/CodeSystem\n  method: get\n  operationId: search_fhir_R4_CodeSystem_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/CodeSystem/{rid}\n\
  \  method: get\n  operationId: read_fhir_R4_CodeSystem__rid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/ValueSet\n  method: get\n  operationId: search_fhir_R4_ValueSet_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n\
  \    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/ValueSet/{rid}\n  method: get\n  operationId: read_fhir_R4_ValueSet__rid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/ConceptMap\n  method: get\n  operationId: search_fhir_R4_ConceptMap_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n\
  \    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/ConceptMap/{rid}\n  method: get\n  operationId: read_fhir_R4_ConceptMap__rid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4\n  method: post\n  operationId: transaction_fhir_R4_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - anpheros/patterns\n\
  \    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fhir/R4/Patient/{rid}/$everything\n  method: get\n  operationId: everything_fhir_R4_Patient__rid___everything_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/Patient/{rid}/$summary\n  method: get\n  operationId: summary_fhir_R4_Patient__rid___summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/{resource_type}/$validate\n  method: post\n  operationId: validate_resource_fhir_R4__resource_type___validate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n\
  \    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/{resource_type}\n  method: get\n  operationId: search_fhir_R4__resource_type__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/{resource_type}\n  method: post\n  operationId: create_fhir_R4__resource_type__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fhir/R4/{resource_type}/{rid}\n  method: get\n  operationId: read_fhir_R4__resource_type___rid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n   \
  \ - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/{resource_type}/{rid}\n  method: put\n  operationId: update_fhir_R4__resource_type___rid__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fhir/R4/{resource_type}/{rid}\n  method: delete\n  operationId: delete_fhir_R4__resource_type___rid__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fhir/R4/{resource_type}/{rid}/_history\n  method: get\n  operationId: history_fhir_R4__resource_type___rid___history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n\
  \    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fhir/R4/{resource_type}/{rid}/_history/{vid}\n  method: get\n  operationId: vread_fhir_R4__resource_type___rid___history__vid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - anpheros/patterns\n    - fhirUser\n    - offline_access\n    - openid\n    - patient/*.rs\n    - patient/AllergyIntolerance.rs\n    - patient/Condition.rs\n    - patient/DocumentReference.rs\n    - patient/MedicationStatement.rs\n    - patient/Observation.rs\n    - patient/Observation.rs?category=laboratory\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/icd/10-to-11/{code}\n  method: get\n  operationId: convert_v1_icd_10_to_11__code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/icd/11/search\n\
  \  method: get\n  operationId: search11_v1_icd_11_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/icd/11/{code}\n  method: get\n  operationId: lookup11_v1_icd_11__code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: get\n  operationId: authorize_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: token_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /oauth/revoke\n  method: post\n  operationId: revoke_oauth_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me/patients/{patient_id}/specialties\n  method: get\n  operationId: my_specialties_me_patients__patient_id__specialties_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/patients\n  method: get\n  operationId: my_patients_me_patients_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/patients/{patient_id}/grants\n  method: get\n  operationId: my_grants_me_patients__patient_id__grants_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/patients/{patient_id}/grants/{grant_id}/revoke\n  method: post\n  operationId: my_revoke_me_patients__patient_id__grants__grant_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\n\n# --- truncated at 32 KB (71 KB total) ---\n# Full source: https://artifacts.apis.io/anpheros-com/agentic-access/anpheros-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/anpheros-com/agentic-access/anpheros-com-agentic-access.yml
summary_line: 148 operations · 57 acting · 8 human-in-the-loop
tags:
- Health
- Digital Health
- FHIR
- Medical Records
---
