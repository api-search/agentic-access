---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 14
api_specs:
- filename: ivive-app-auth-api-openapi.yml
  format: yaml
  label: ivive.app Auth API
  slug: ivive-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-auth-api-openapi.yml
- filename: ivive-app-correction-equations-api-openapi.yml
  format: yaml
  label: ivive.app Correction Equations API
  slug: ivive-app-correction-equations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-correction-equations-api-openapi.yml
- filename: ivive-app-health-api-openapi.yml
  format: yaml
  label: ivive.app Health API
  slug: ivive-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-health-api-openapi.yml
- filename: ivive-app-ivivc-api-openapi.yml
  format: yaml
  label: ivive.app Ivivc API
  slug: ivive-app-ivivc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-ivivc-api-openapi.yml
- filename: ivive-app-ivive-api-openapi.yml
  format: yaml
  label: ivive.app Ivive API
  slug: ivive-app-ivive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-ivive-api-openapi.yml
- filename: ivive-app-library-api-openapi.yml
  format: yaml
  label: ivive.app Library API
  slug: ivive-app-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-library-api-openapi.yml
- filename: ivive-app-molecule-api-openapi.yml
  format: yaml
  label: ivive.app Molecule API
  slug: ivive-app-molecule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-molecule-api-openapi.yml
- filename: ivive-app-pk-api-openapi.yml
  format: yaml
  label: ivive.app Pk API
  slug: ivive-app-pk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-pk-api-openapi.yml
- filename: ivive-app-prediction-api-openapi.yml
  format: yaml
  label: ivive.app Prediction API
  slug: ivive-app-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-prediction-api-openapi.yml
- filename: ivive-app-reference-compounds-api-openapi.yml
  format: yaml
  label: ivive.app Reference Compounds API
  slug: ivive-app-reference-compounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-reference-compounds-api-openapi.yml
- filename: ivive-app-scaling-api-openapi.yml
  format: yaml
  label: ivive.app Scaling API
  slug: ivive-app-scaling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ivive-app/openapi/ivive-app-scaling-api-openapi.yml
consequence_counts:
  read: 14
  safety-critical: 1
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: ivive.app Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/auth/api-keys/{key_id}
operation_count: 36
overview: 'ivive.app exposes 36 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 21 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ivive.app
provider_slug: ivive-app
slug: ivive-app-agentic-access
source_filename: ivive-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/ivive-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    acting: 22\n    connected: 14\n  by_consequence:\n    write: 21\n    read: 14\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/molecule/parse\n  method: post\n  operationId: parse_molecule_api_molecule_parse_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/molecule/by-name\n  method: post\n  operationId: structure_by_name_api_molecule_by_name_post\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/register\n  method: post\n  operationId: register_api_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/login\n  method: post\n  operationId: login_api_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/me\n  method: get\n  operationId: me_api_auth_me_get\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/me\n  method: delete\n  operationId: delete_me_api_auth_me_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ivive/clhep\n  method: post\n  operationId: calculate_clhep_api_ivive_clhep_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ivive/batch\n  method: post\n  operationId: calculate_batch_api_ivive_batch_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ivive/target-clint\n  method: post\n  operationId:\
  \ target_clint_api_ivive_target_clint_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ivive/sensitivity\n  method: post\n  operationId: sensitivity_api_ivive_sensitivity_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ivivc/datasets\n  method: post\n  operationId: upload_dataset_api_ivivc_datasets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ivivc/datasets/{dataset_id}\n  method: patch\n  operationId: rename_dataset_api_ivivc_datasets__dataset_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ivivc/models\n  method: get\n  operationId: list_models_api_ivivc_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ivivc/models\n  method: post\n  operationId: fit_model_api_ivivc_models_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ivivc/models/{model_name}\n  method: get\n  operationId: get_model_api_ivivc_models__model_name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ivivc/models/{model_name}/predict\n  method: post\n  operationId: predict_api_ivivc_models__model_name__predict_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ivivc/models/{model_name}/plot\n  method: get\n  operationId: get_plot_api_ivivc_models__model_name__plot_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/auth/api-keys\n  method: get\n  operationId: list_api_keys_api_auth_api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/api-keys\n  method: post\n  operationId: create_api_key_api_auth_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/api-keys/{key_id}\n  method: delete\n  operationId: revoke_api_key_api_auth_api_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /api/reference-compounds\n  method: get\n  operationId: get_reference_compounds_api_reference_compounds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/correction-equations\n  method: get\n  operationId: list_correction_equations_api_correction_equations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/correction-equations\n  method: post\n  operationId: save_correction_equation_api_correction_equations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/correction-equations/{equation_id}\n\
  \  method: get\n  operationId: get_correction_equation_api_correction_equations__equation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/correction-equations/{equation_id}\n  method: delete\n  operationId: delete_correction_equation_api_correction_equations__equation_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/correction-equations/fit\n  method: post\n  operationId: preview_correction_fit_api_correction_equations_fit_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pk/parameters\n  method: post\n  operationId:\
  \ calculate_pk_api_pk_parameters_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/prediction/values\n  method: post\n  operationId: predict_values_api_prediction_values_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/prediction/similarity\n  method: post\n  operationId: similar_drugs_api_prediction_similarity_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/prediction/measured-analogues\n\
  \  method: post\n  operationId: measured_analogues_api_prediction_measured_analogues_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/prediction/structures\n  method: post\n  operationId: predict_structures_api_prediction_structures_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/prediction/sdf\n  method: post\n  operationId: parse_sdf_api_prediction_sdf_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/scaling/allometric\n  method: post\n  operationId: allometric_scaling_api_scaling_allometric_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/library/prepare\n  method: post\n  operationId: prepare_library_api_library_prepare_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/library/analogues\n  method: post\n  operationId: library_analogues_api_library_analogues_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/health\n  method: get\n  operationId: health_check_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ivive-app/agentic-access/ivive-app-agentic-access.yml
summary_line: 36 operations · 22 acting · 1 human-in-the-loop
tags:
- Company
- IVIVE
- Drug Discovery
- Hepatic Clearance
- Open Source
---
