---
acting_count: 40
action_class_counts:
  acting: 40
  connected: 41
api_specs:
- filename: optimly-ai-api-keys-api-openapi.yml
  format: yaml
  label: Optimly Api Keys API
  slug: optimly-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-api-keys-api-openapi.yml
- filename: optimly-ai-attribution-api-openapi.yml
  format: yaml
  label: Optimly Attribution API
  slug: optimly-ai-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-attribution-api-openapi.yml
- filename: optimly-ai-brand-api-openapi.yml
  format: yaml
  label: Optimly Brand API
  slug: optimly-ai-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-brand-api-openapi.yml
- filename: optimly-ai-brands-api-openapi.yml
  format: yaml
  label: Optimly Brands API
  slug: optimly-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-brands-api-openapi.yml
- filename: optimly-ai-feedback-api-openapi.yml
  format: yaml
  label: Optimly Feedback API
  slug: optimly-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-feedback-api-openapi.yml
- filename: optimly-ai-healthz-api-openapi.yml
  format: yaml
  label: Optimly Healthz API
  slug: optimly-ai-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-healthz-api-openapi.yml
- filename: optimly-ai-internal-api-openapi.yml
  format: yaml
  label: Optimly Internal API
  slug: optimly-ai-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-internal-api-openapi.yml
- filename: optimly-ai-marketing-api-openapi.yml
  format: yaml
  label: Optimly Marketing API
  slug: optimly-ai-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-marketing-api-openapi.yml
- filename: optimly-ai-marketing-preferences-api-openapi.yml
  format: yaml
  label: Optimly Marketing Preferences API
  slug: optimly-ai-marketing-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-marketing-preferences-api-openapi.yml
- filename: optimly-ai-me-api-openapi.yml
  format: yaml
  label: Optimly Me API
  slug: optimly-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-me-api-openapi.yml
- filename: optimly-ai-notification-preferences-api-openapi.yml
  format: yaml
  label: Optimly Notification Preferences API
  slug: optimly-ai-notification-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-notification-preferences-api-openapi.yml
- filename: optimly-ai-oauth-api-openapi.yml
  format: yaml
  label: Optimly OAuth API
  slug: optimly-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-oauth-api-openapi.yml
- filename: optimly-ai-onboarding-api-openapi.yml
  format: yaml
  label: Optimly Onboarding API
  slug: optimly-ai-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-onboarding-api-openapi.yml
- filename: optimly-ai-optimly-api-openapi.yml
  format: yaml
  label: Optimly Optimly API
  slug: optimly-ai-optimly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-optimly-api-openapi.yml
- filename: optimly-ai-public-api-openapi.yml
  format: yaml
  label: Optimly Public API
  slug: optimly-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-public-api-openapi.yml
- filename: optimly-ai-readyz-api-openapi.yml
  format: yaml
  label: Optimly Readyz API
  slug: optimly-ai-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-readyz-api-openapi.yml
- filename: optimly-ai-recommendations-api-openapi.yml
  format: yaml
  label: Optimly Recommendations API
  slug: optimly-ai-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-recommendations-api-openapi.yml
- filename: optimly-ai-reports-api-openapi.yml
  format: yaml
  label: Optimly Reports API
  slug: optimly-ai-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-reports-api-openapi.yml
- filename: optimly-ai-vault-api-openapi.yml
  format: yaml
  label: Optimly Vault API
  slug: optimly-ai-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-vault-api-openapi.yml
- filename: optimly-ai-webhooks-api-openapi.yml
  format: yaml
  label: Optimly Webhooks API
  slug: optimly-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-webhooks-api-openapi.yml
- filename: optimly-ai-well-known-api-openapi.yml
  format: yaml
  label: Optimly .well Known API
  slug: optimly-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimly-ai/openapi/optimly-ai-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 41
  safety-critical: 2
  write: 37
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Optimly Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/api-keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/oauth/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /internal/health
operation_count: 81
overview: 'Optimly exposes 81 API operations that an AI agent could call, of which 40 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 41 read, 37 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Optimly
provider_slug: optimly-ai
slug: optimly-ai-agentic-access
source_filename: optimly-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/optimly-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 81\n  by_action_class:\n    connected: 41\n    acting: 40\n  by_consequence:\n    read: 41\n    write: 37\n    physical: 1\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: readyz_readyz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /internal/scheduler/run-schedules\n  method: post\n  operationId: scheduler_run_schedules_internal_scheduler_run_schedules_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/scheduler/marketing-scan\n  method: post\n  operationId: scheduler_marketing_scan_internal_scheduler_marketing_scan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/scheduler/sweep\n  method: post\n  operationId: scheduler_sweep_internal_scheduler_sweep_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/digest/daily\n  method: get\n  operationId: digest_daily_internal_digest_daily_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/traffic/ingest\n  method: post\n  operationId: traffic_ingest_internal_traffic_ingest_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/reports/traffic-weekly\n  method: post\n  operationId: reports_traffic_weekly_internal_reports_traffic_weekly_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/index/add-brand\n  method: post\n  operationId: index_add_brand_internal_index_add_brand_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/index/remove-brand\n  method: post\n  operationId: index_remove_brand_internal_index_remove_brand_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /internal/magic-id/rotate\n  method: post\n  operationId: magic_id_rotate_internal_magic_id_rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/magic-id/survey\n  method: post\n  operationId: magic_id_survey_internal_magic_id_survey_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/health\n  method: post\n  operationId: deploy_verification_internal_health_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me\n  method: get\n  operationId: get_me_api_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notification-preferences\n  method: patch\n  operationId: patch_notification_preferences_api_notification_preferences_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/marketing-preferences\n  method: get\n  operationId: get_marketing_preferences_api_marketing_preferences_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/marketing-preferences\n  method: patch\n  operationId: update_marketing_preferences_api_marketing_preferences_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/marketing/unsubscribe/{token}\n  method: get\n  operationId: unsubscribe_page_api_marketing_unsubscribe__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/marketing/unsubscribe/{token}\n  method: post\n  operationId: unsubscribe_api_marketing_unsubscribe__token__post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/feedback\n  method: post\n  operationId: create_feedback_api_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/brands\n  method: get\n  operationId: list_brands_api_brands_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/brands\n  method: post\n  operationId: create_brand_api_brands_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/brands/{brand_id}\n  method: patch\n  operationId: patch_brand_api_brands__brand_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/brands/{brand_id}/attribution\n  method: get\n  operationId: get_attribution_api_brands__brand_id__attribution_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/brands/{brand_id}/home\n  method: get\n  operationId: get_home_api_brands__brand_id__home_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/brands/{brand_id}/vault\n  method: get\n  operationId: get_vault_api_brands__brand_id__vault_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/brands/{brand_id}/vault/versions\n  method: get\n  operationId: list_versions_api_brands__brand_id__vault_versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/brands/{brand_id}/vault/versions\n  method: post\n  operationId: publish_new_version_api_brands__brand_id__vault_versions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/brands/{brand_id}/vault/versions/{version}\n  method: get\n  operationId: get_version_api_brands__brand_id__vault_versions__version__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/brands/{brand_id}/reports\n  method: get\n  operationId: list_reports_api_brands__brand_id__reports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/brands/{brand_id}/reports\n  method: post\n  operationId: click_generate_report_api_brands__brand_id__reports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reports/{report_id}\n\
  \  method: get\n  operationId: get_report_api_reports__report_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/{report_id}/view\n  method: post\n  operationId: record_report_view_api_reports__report_id__view_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reports/{report_id}/questions\n  method: get\n  operationId: get_report_questions_api_reports__report_id__questions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/{report_id}/sources\n  method: get\n  operationId: get_report_sources_api_reports__report_id__sources_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/brands/{brand_id}/recommendations\n  method: get\n  operationId: list_brand_recommendations_api_brands__brand_id__recommendations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/{report_id}/recommendations\n  method: get\n  operationId: list_report_recommendations_api_reports__report_id__recommendations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/recommendations/{rec_id}\n  method: patch\n  operationId: patch_recommendation_api_recommendations__rec_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/onboarding/website\n  method: post\n  operationId: start_onboarding_api_onboarding_website_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/onboarding/claim-preview\n  method: get\n  operationId: claim_preview_api_onboarding_claim_preview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/onboarding/{brand_id}/finish\n  method: post\n  operationId: finish_onboarding_route_api_onboarding__brand_id__finish_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/onboarding/{brand_id}/status\n  method: get\n  operationId: onboarding_status_api_onboarding__brand_id__status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/onboarding/{brand_id}/interview/answers/{question_id}\n  method: put\n  operationId: save_interview_answer_route_api_onboarding__brand_id__interview_answers__question_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/onboarding/{brand_id}/interview/complete\n\
  \  method: post\n  operationId: complete_interview_route_api_onboarding__brand_id__interview_complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/onboarding/{brand_id}/interview/skip\n  method: post\n  operationId: skip_interview_route_api_onboarding__brand_id__interview_skip_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/api-keys\n  method: get\n  operationId: list_api_keys_api_api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/api-keys\n  method: post\n  operationId: create_api_key_api_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/api-keys/{key_id}\n  method: delete\n  operationId: revoke_api_key_api_api_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/public/claim-context\n  method: get\n  operationId: claim_context_api_public_claim_context_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/brands\n  method: get\n  operationId: list_keyed_brands_api_v2_brands_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/brands\n  method: post\n  operationId: create_keyed_brand_api_v2_brands_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/brand\n  method: get\n  operationId: get_brand_api_v2_brand_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/vault\n  method: get\n  operationId: get_keyed_vault_api_v2_vault_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/vault\n  method: put\n  operationId: put_keyed_vault_api_v2_vault_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/recommendations\n  method: get\n  operationId: get_keyed_recommendations_api_v2_recommendations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/recommendations/{rec_id}\n  method: patch\n  operationId: patch_keyed_recommendation_api_v2_recommendations__rec_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/reports\n  method: get\n  operationId: get_keyed_reports_api_v2_reports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/reports/{report_id}\n  method: get\n  operationId: get_keyed_report_api_v2_reports__report_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/reports/{report_id}/questions\n  method: get\n  operationId: get_keyed_report_questions_api_v2_reports__report_id__questions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/reports/{report_id}/sources\n\
  \  method: get\n  operationId: get_keyed_report_sources_api_v2_reports__report_id__sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/attribution\n  method: get\n  operationId: get_keyed_attribution_api_v2_attribution_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/vault/versions\n  method: get\n  operationId: list_keyed_vault_versions_api_v2_vault_versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/vault/versions/{version}\n  method: get\n  operationId: get_keyed_vault_version_api_v2_vault_versions__version__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/{rest}\n  method: get\n  operationId: api_v1_gone_api_v1__rest__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/{rest}\n  method: patch\n  operationId: api_v1_gone_api_v1__rest__get\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/{rest}\n  method: post\n  operationId: api_v1_gone_api_v1__rest__get\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/{rest}\n  method: put\n  operationId: api_v1_gone_api_v1__rest__get\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/{rest}\n  method: delete\n  operationId: api_v1_gone_api_v1__rest__get\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/clerk\n  method: post\n  operationId: clerk_webhook_webhooks_clerk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/resend\n  method: post\n  operationId: resend_webhook_webhooks_resend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-protected-resource/api/mcp\n  method: get\n  operationId: protected_resource__well_known_oauth_protected_resource_api_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protected_resource__well_known_oauth_protected_resource_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server/api/mcp\n  method: get\n  operationId: authorization_server__well_known_oauth_authorization_server_api_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: authorization_server__well_known_oauth_authorization_server_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openid-configuration/api/mcp\n  method: get\n  operationId: openid_configuration__well_known_openid_configuration_api_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openid-configuration\n  method: get\n  operationId:\
  \ openid_configuration__well_known_openid_configuration_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/authorize\n  method: post\n  operationId: authorize_api_oauth_authorize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oauth/token\n  method: post\n  operationId: token_api_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oauth/revoke\n  method: post\n  operationId:\
  \ revoke_api_oauth_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/oauth/connections\n  method: get\n  operationId: list_connections_api_oauth_connections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/connections/{connection_id}\n  method: delete\n  operationId: delete_connection_api_oauth_connections__connection_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n"
source_yaml_url: https://artifacts.apis.io/optimly-ai/agentic-access/optimly-ai-agentic-access.yml
summary_line: 81 operations · 40 acting · 2 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Brand Index
- Data API
- Platform
---
