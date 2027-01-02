---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 18
api_specs:
- filename: vorticity-addusertodb-api-openapi.yml
  format: yaml
  label: Vorticity Addusertodb API
  slug: vorticity-addusertodb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-addusertodb-api-openapi.yml
- filename: vorticity-api-key-api-openapi.yml
  format: yaml
  label: Vorticity Api Key API
  slug: vorticity-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-api-key-api-openapi.yml
- filename: vorticity-databank-api-openapi.yml
  format: yaml
  label: Vorticity Databank API
  slug: vorticity-databank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-databank-api-openapi.yml
- filename: vorticity-health-api-openapi.yml
  format: yaml
  label: Vorticity Health API
  slug: vorticity-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-health-api-openapi.yml
- filename: vorticity-info-api-openapi.yml
  format: yaml
  label: Vorticity Info API
  slug: vorticity-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-info-api-openapi.yml
- filename: vorticity-margin-api-openapi.yml
  format: yaml
  label: Vorticity Margin API
  slug: vorticity-margin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-margin-api-openapi.yml
- filename: vorticity-qrcode-api-openapi.yml
  format: yaml
  label: Vorticity Qrcode API
  slug: vorticity-qrcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-qrcode-api-openapi.yml
- filename: vorticity-retrieve-api-openapi.yml
  format: yaml
  label: Vorticity Retrieve API
  slug: vorticity-retrieve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-retrieve-api-openapi.yml
- filename: vorticity-stop-api-openapi.yml
  format: yaml
  label: Vorticity Stop API
  slug: vorticity-stop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-stop-api-openapi.yml
- filename: vorticity-stripe-api-openapi.yml
  format: yaml
  label: Vorticity Stripe API
  slug: vorticity-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-stripe-api-openapi.yml
- filename: vorticity-submit-api-openapi.yml
  format: yaml
  label: Vorticity Submit API
  slug: vorticity-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-submit-api-openapi.yml
- filename: vorticity-var-api-openapi.yml
  format: yaml
  label: Vorticity Var API
  slug: vorticity-var-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-var-api-openapi.yml
consequence_counts:
  read: 18
  safety-critical: 7
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 7
kind: agentic-access
layout: agentic-access
method: generated
name: Vorticity Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /stop/analysis/{analysis_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /stop/analysis/{identity_id}/{analysis_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /stop/build/{box_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /stop/build/{identity_id}/{box_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /stop/job/{identity_id}/{job_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /stop/job/{job_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /var/stop_job/{job_id}
operation_count: 46
overview: 'Vorticity exposes 46 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 21 write, and 7 safety-critical.


  7 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vorticity
provider_slug: vorticity
slug: vorticity-agentic-access
source_filename: vorticity-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/vorticity-asclepius-openapi.yml, openapi/vorticity-plutus-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 18\n    acting: 28\n  by_consequence:\n    read: 18\n    write: 21\n    safety-critical: 7\n  human_in_the_loop_required: 7\noperations:\n- path: /stripe/prices/{identity_id}\n  method: get\n  operationId: get_prices_stripe_prices__identity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stripe/prices\n  method: get\n  operationId: get_prices_stripe_prices_get\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stripe/paymentmethods/{identity_id}\n  method: get\n  operationId: get_paymentmethods_stripe_paymentmethods__identity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stripe/paymentmethods/\n  method: get\n  operationId: get_paymentmethods_stripe_paymentmethods__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stripe/balance/{identity_id}\n  method: get\n  operationId: get_balance_stripe_balance__identity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stripe/balance/\n  method: get\n  operationId: get_balance_stripe_balance__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stripe/setupintent/{identity_id}\n  method: post\n  operationId: post_setupintent_stripe_setupintent__identity_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stripe/setupintent/\n  method: post\n  operationId: post_setupintent_stripe_setupintent__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stripe/address/{identity_id}\n  method: get\n  operationId: get_address_stripe_address__identity_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stripe/address/{identity_id}\n  method: post\n  operationId: update_customer_info_stripe_address__identity_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stripe/address/\n  method: get\n  operationId: get_address_stripe_address__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stripe/address/\n  method: post\n  operationId: update_customer_info_stripe_address__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stripe/paymentmethods/default/{identity_id}\n  method: post\n  operationId: update_customer_info_stripe_paymentmethods_default__identity_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stripe/paymentmethods/default/\n  method: post\n  operationId: update_customer_info_stripe_paymentmethods_default__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /submit/file/{identity_id}\n  method: post\n  operationId: submit_file_submit_file__identity_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /submit/file/\n  method: post\n  operationId: submit_file_submit_file__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /submit/upload-url/{identity_id}\n  method: get\n  operationId: create_presigned_upload_submit_upload_url__identity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /submit/upload-url\n  method: get\n  operationId: create_presigned_upload_submit_upload_url_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submit/system/{identity_id}\n  method: post\n  operationId: submit_system_submit_system__identity_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /submit/system\n  method: post\n  operationId: submit_system_submit_system_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /submit/job/{identity_id}\n  method: post\n  operationId: submit_job_submit_job__identity_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /submit/job\n  method: post\n  operationId: submit_job_submit_job_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /submit/analysis/{identity_id}\n  method: post\n  operationId: submit_analysis_submit_analysis__identity_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /submit/analysis\n  method: post\n  operationId: submit_analysis_submit_analysis_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /retrieve/job/{job_id}/{identity_id}\n  method: get\n  operationId: retrieve_job_retrieve_job__job_id___identity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retrieve/job/{job_id}\n  method: get\n  operationId: retrieve_job_retrieve_job__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /databank\n  method: get\n  operationId: get_databank_databank_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stop/build/{identity_id}/{box_id}\n  method: post\n  operationId: stop_build_stop_build__identity_id___box_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /stop/build/{box_id}\n  method: post\n  operationId:\
  \ stop_build_stop_build__box_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /stop/job/{identity_id}/{job_id}\n  method: post\n  operationId: stop_job_stop_job__identity_id___job_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /stop/job/{job_id}\n  method: post\n  operationId: stop_job_stop_job__job_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /stop/analysis/{identity_id}/{analysis_id}\n  method: post\n  operationId: stop_analysis_stop_analysis__identity_id___analysis_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /stop/analysis/{analysis_id}\n  method: post\n  operationId: stop_analysis_stop_analysis__analysis_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /addusertodb/{identity_id}\n  method: post\n  operationId: add_user_to_db_addusertodb__identity_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /addusertodb/\n  method: post\n  operationId: add_user_to_db_addusertodb__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /qrcode/\n  method: post\n  operationId: qr_scanned_qrcode__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-key/{identity_id}\n  method: get\n  operationId: api_key_api_key__identity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-key\n  method: get\n  operationId: api_key_api_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /var/submit_job/montecarlo/{data_format}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /var/submit_job/historical/{data_format}\n\
  \  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /margin/submit_job/montecarlo/{data_format}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /margin/submit_job/historical/{data_format}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /margin/get_correlations/{data_format}\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /var/get_job/{job_id}/{data_type}/{data_format}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /var/stop_job/{job_id}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vorticity/agentic-access/vorticity-agentic-access.yml
summary_line: 46 operations · 28 acting · 7 human-in-the-loop
tags:
- Company
- Scientific Computing
- Semiconductors
- High Performance Computing
- Simulation
- Risk Management
- Molecular Dynamics
- GPU Computing
---
