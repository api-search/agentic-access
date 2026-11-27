---
acting_count: 63
action_class_counts:
  acting: 63
  connected: 32
api_specs:
- filename: goodeye-dev-admin-api-openapi.yml
  format: yaml
  label: Goodeye Admin API
  slug: goodeye-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-admin-api-openapi.yml
- filename: goodeye-dev-api-keys-api-openapi.yml
  format: yaml
  label: Goodeye Api Keys API
  slug: goodeye-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-api-keys-api-openapi.yml
- filename: goodeye-dev-audit-api-openapi.yml
  format: yaml
  label: Goodeye Audit API
  slug: goodeye-dev-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-audit-api-openapi.yml
- filename: goodeye-dev-auth-api-openapi.yml
  format: yaml
  label: Goodeye Auth API
  slug: goodeye-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-auth-api-openapi.yml
- filename: goodeye-dev-billing-api-openapi.yml
  format: yaml
  label: Goodeye Billing API
  slug: goodeye-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-billing-api-openapi.yml
- filename: goodeye-dev-design-api-openapi.yml
  format: yaml
  label: Goodeye Design API
  slug: goodeye-dev-design-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-design-api-openapi.yml
- filename: goodeye-dev-i-api-openapi.yml
  format: yaml
  label: Goodeye I API
  slug: goodeye-dev-i-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-i-api-openapi.yml
- filename: goodeye-dev-image-generators-api-openapi.yml
  format: yaml
  label: Goodeye Image Generators API
  slug: goodeye-dev-image-generators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-image-generators-api-openapi.yml
- filename: goodeye-dev-images-api-openapi.yml
  format: yaml
  label: Goodeye Images API
  slug: goodeye-dev-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-images-api-openapi.yml
- filename: goodeye-dev-invitations-api-openapi.yml
  format: yaml
  label: Goodeye Invitations API
  slug: goodeye-dev-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-invitations-api-openapi.yml
- filename: goodeye-dev-login-api-openapi.yml
  format: yaml
  label: Goodeye Login API
  slug: goodeye-dev-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-login-api-openapi.yml
- filename: goodeye-dev-me-api-openapi.yml
  format: yaml
  label: Goodeye Me API
  slug: goodeye-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-me-api-openapi.yml
- filename: goodeye-dev-notifications-api-openapi.yml
  format: yaml
  label: Goodeye Notifications API
  slug: goodeye-dev-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-notifications-api-openapi.yml
- filename: goodeye-dev-referrals-api-openapi.yml
  format: yaml
  label: Goodeye Referrals API
  slug: goodeye-dev-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-referrals-api-openapi.yml
- filename: goodeye-dev-register-api-openapi.yml
  format: yaml
  label: Goodeye Register API
  slug: goodeye-dev-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-register-api-openapi.yml
- filename: goodeye-dev-skills-api-openapi.yml
  format: yaml
  label: Goodeye Skills API
  slug: goodeye-dev-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-skills-api-openapi.yml
- filename: goodeye-dev-teams-api-openapi.yml
  format: yaml
  label: Goodeye Teams API
  slug: goodeye-dev-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-teams-api-openapi.yml
- filename: goodeye-dev-templates-api-openapi.yml
  format: yaml
  label: Goodeye Templates API
  slug: goodeye-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-templates-api-openapi.yml
- filename: goodeye-dev-verifiers-api-openapi.yml
  format: yaml
  label: Goodeye Verifiers API
  slug: goodeye-dev-verifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-verifiers-api-openapi.yml
- filename: goodeye-dev-webhooks-api-openapi.yml
  format: yaml
  label: Goodeye Webhooks API
  slug: goodeye-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodeye-dev/openapi/goodeye-dev-webhooks-api-openapi.yml
consequence_counts:
  physical: 7
  read: 32
  safety-critical: 18
  write: 38
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 18
kind: agentic-access
layout: agentic-access
method: generated
name: Goodeye Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /image-generators/{generator_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /skills
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /skills/{id_or_slug}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /skills/{id_or_slug}/archive
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /skills/{id_or_slug}/audit
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /skills/{id_or_slug}/files
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /skills/{id_or_slug}/grants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /skills/{id_or_slug}/grants
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /skills/{id_or_slug}/leave
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /skills/{id_or_slug}/optimize
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /skills/{id_or_slug}/optimize-description
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /skills/{id_or_slug}/safety-check
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /skills/{id_or_slug}/teach
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /skills/{id_or_slug}/transfer-ownership
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /skills/{id_or_slug}/unarchive
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /skills/{id_or_slug}/versions/{version}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /templates/{template_identifier}/safety-check
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /verifiers/{verifier_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/credits/purchase
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /image-generators
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /image-generators/{generator_id}/runs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /teams/{team_identifier}/transfer-ownership
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /templates/{template_identifier}/transfer-ownership
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /verifiers
operation_count: 95
overview: 'Goodeye exposes 95 API operations that an AI agent could call, of which 63 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 38 write, 7 physical, and 18 safety-critical.


  18 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Goodeye
provider_slug: goodeye-dev
slug: goodeye-dev-agentic-access
source_filename: goodeye-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/goodeye-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 95\n  by_action_class:\n    connected: 32\n    acting: 63\n  by_consequence:\n    read: 32\n    write: 38\n    safety-critical: 18\n    physical: 7\n  human_in_the_loop_required: 18\noperations:\n- path: /admin/analytics\n  method: get\n  operationId: admin_analytics_admin_analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /register\n  method: post\n  operationId: register_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /login\n  method: post\n  operationId: login_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /register/verify\n  method: post\n  operationId: register_verify_register_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /login/verify\n  method: post\n  operationId: login_verify_login_verify_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/exchange\n  method: post\n  operationId: exchange_auth_exchange_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId: me_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: patch\n  operationId: patch_me_me_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/rename-handle\n  method: post\n  operationId: rename_handle_route_me_rename_handle_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys\n  method: post\n  operationId: create_key_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys\n  method: get\n  operationId: list_api_keys_route_api_keys_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/{key_id}\n  method: delete\n  operationId: delete_key_api_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audit/skill-prompt\n  method: get\n  operationId: skill_prompt_audit_skill_prompt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /design/skill-prompt\n  method: get\n  operationId: skill_prompt_design_skill_prompt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills\n  method: get\n  operationId:\
  \ list_skills_route_skills_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills\n  method: post\n  operationId: create_skill_route_skills_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/search\n  method: post\n  operationId: search_skills_route_skills_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills/{id_or_slug}/files\n  method: get\n  operationId: get_skill_file_route_skills__id_or_slug__files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills/{id_or_slug}/files\n  method: patch\n  operationId: update_skill_files_route_skills__id_or_slug__files_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/{id_or_slug}\n  method: get\n  operationId: get_skill_route_skills__id_or_slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills/{id_or_slug}\n  method: delete\n  operationId: delete_skill_route_skills__id_or_slug__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/{id_or_slug}/versions/{version}\n  method: get\n  operationId: get_skill_version_route_skills__id_or_slug__versions__version__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills/{id_or_slug}/versions/{version}\n  method: delete\n  operationId: delete_skill_version_route_skills__id_or_slug__versions__version__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/{id_or_slug}/lineage\n  method: get\n  operationId:\
  \ get_skill_lineage_route_skills__id_or_slug__lineage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills/{id_or_slug}/teach\n  method: post\n  operationId: teach_skill_route_skills__id_or_slug__teach_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/{id_or_slug}/optimize\n  method: post\n  operationId: optimize_skill_route_skills__id_or_slug__optimize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n\
  \    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/{id_or_slug}/optimize-description\n  method: post\n  operationId: optimize_description_route_skills__id_or_slug__optimize_description_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/{id_or_slug}/audit\n  method: post\n  operationId: audit_skill_route_skills__id_or_slug__audit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/{id_or_slug}/archive\n\
  \  method: post\n  operationId: archive_skill_route_skills__id_or_slug__archive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/{id_or_slug}/unarchive\n  method: post\n  operationId: unarchive_skill_route_skills__id_or_slug__unarchive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/{id_or_slug}/grants\n  method: post\n  operationId: grant_skill_route_skills__id_or_slug__grants_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/{id_or_slug}/grants\n  method: get\n  operationId: list_skill_grants_route_skills__id_or_slug__grants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills/{id_or_slug}/grants\n  method: delete\n  operationId: revoke_skill_grant_route_skills__id_or_slug__grants_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/{id_or_slug}/leave\n\
  \  method: post\n  operationId: leave_shared_skill_route_skills__id_or_slug__leave_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/{id_or_slug}/safety-check\n  method: post\n  operationId: check_skill_safety_route_skills__id_or_slug__safety_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /skills/{id_or_slug}/transfer-ownership\n  method: post\n  operationId: transfer_skill_ownership_route_skills__id_or_slug__transfer_ownership_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /templates\n  method: get\n  operationId: list_templates_route_templates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates\n  method: post\n  operationId: publish_template_version_route_templates_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/search\n  method: post\n  operationId: search_templates_route_templates_search_post\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/fork\n  method: post\n  operationId: fork_template_route_templates_fork_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{template_identifier}/versions/{version}\n  method: delete\n  operationId: unpublish_template_version_route_templates__template_identifier__versions__version__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{template_identifier}/versions/{version}/permanent\n\
  \  method: delete\n  operationId: delete_template_version_route_templates__template_identifier__versions__version__permanent_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{template_identifier}/versions/{version}/deprecate\n  method: post\n  operationId: deprecate_template_version_route_templates__template_identifier__versions__version__deprecate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{template_identifier}/safety-check\n  method: post\n  operationId: check_template_safety_route_templates__template_identifier__safety_check_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /templates/{template_identifier}/transfer-ownership\n  method: post\n  operationId: transfer_template_ownership_route_templates__template_identifier__transfer_ownership_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{template_identifier}/archive\n  method: post\n  operationId: archive_template_route_templates__template_identifier__archive_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{template_identifier}/unarchive\n  method: post\n  operationId: unarchive_template_route_templates__template_identifier__unarchive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{template_identifier}/files\n  method: head\n  operationId: get_template_file_route_templates__template_identifier__files_head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{template_identifier}/files\n\
  \  method: get\n  operationId: get_template_file_route_templates__template_identifier__files_head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{template_identifier}\n  method: delete\n  operationId: delete_template_route_templates__template_identifier__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{identifier}\n  method: get\n  operationId: get_template_route_templates__identifier__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams\n  method: post\n  operationId: create_team_route_teams_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams\n  method: get\n  operationId: list_teams_route_teams_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_identifier}\n  method: delete\n  operationId: delete_team_route_teams__team_identifier__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_identifier}/members\n  method: get\n  operationId: list_team_members_route_teams__team_identifier__members_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{team_identifier}/members\n  method: post\n  operationId: add_team_member_route_teams__team_identifier__members_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_identifier}/members/{user_identifier}\n  method: delete\n  operationId: remove_team_member_route_teams__team_identifier__members__user_identifier__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /teams/{team_identifier}/transfer-ownership\n  method: post\n  operationId: transfer_team_ownership_route_teams__team_identifier__transfer_ownership_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invitations\n  method: get\n  operationId: list_invitations_route_invitations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invitations/{invitation_id}/accept\n  method: post\n  operationId: accept_invitation_route_invitations__invitation_id__accept_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invitations/{invitation_id}/decline\n  method: post\n  operationId: decline_invitation_route_invitations__invitation_id__decline_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invitations/{invitation_id}/cancel\n  method: post\n  operationId: cancel_invitation_route_invitations__invitation_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /me/usage\n  method: get\n  operationId: me_usage_me_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image-generators\n  method: post\n  operationId: deploy_image_generator_route_image_generators_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /image-generators\n  method: get\n  operationId: list_image_generators_route_image_generators_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image-generators/{generator_id}\n  method: get\n  operationId: get_image_generator_route_image_generators__generator_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image-generators/{generator_id}\n  method: delete\n  operationId: revoke_image_generator_route_image_generators__generator_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /image-generators/{generator_id}/runs\n  method: post\n  operationId: generate_image_route_image_generators__generator_id__runs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /image-generators/{generator_id}/permanent\n  method: delete\n  operationId: delete_image_generator_route_image_generators__generator_id__permanent_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /i/{token_ext}\n  method: head\n  operationId: serve_image_route_i__token_ext__head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /i/{token_ext}\n  method: get\n  operationId: serve_image_route_i__token_ext__head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /images\n  method: post\n  operationId: upload_image_images_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images\n  method: get\n  operationId: list_images_route_images_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images/{image_id}\n  method: get\n  operationId: get_image_route_images__image_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images/{image_id}\n  method: patch\n  operationId: update_image_route_images__image_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/{image_id}\n  method: delete\n  operationId: delete_image_route_images__image_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notifications/unsubscribe\n  method: get\n  operationId: get_unsubscribe_confirm_notifications_unsubscribe_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notifications/unsubscribe\n  method: post\n  operationId: post_unsubscribe_notifications_unsubscribe_post\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notifications/resubscribe\n  method: post\n  operationId: post_resubscribe_notifications_resubscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /referrals/me\n  method: get\n  operationId: referral_status_route_referrals_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /referrals/redeem\n  method: post\n  operationId: redeem_referral_route_referrals_redeem_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verifiers\n  method: post\n  operationId: deploy_verifier_route_verifiers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verifiers\n  method: get\n  operationId: list_verifiers_route_verifiers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verifiers/{verifier_id}\n  method: get\n  operationId: get_verifier_version_route_verifiers__verifier_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verifiers/{verifier_id}\n  method: delete\n  operationId: revoke_verifier_route_verifiers__verifier_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /verifiers/{verifier_id}/runs\n  method: post\n  operationId: run_verifier_route_verifiers__verifier_id__runs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verifiers/{verifier_id}/permanent\n\
  \  method: delete\n  operationId: delete_verifier_route_verifiers__verifier_id__permanent_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/checkout\n  method: post\n  operationId: billing_checkout_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/subscription/cancel\n  method: post\n  operationId: billing_subscription_cancel_billing_subscription_cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/portal\n  method: post\n  operationId: billing_portal_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/credits/purchase\n  method: post\n  operationId: billing_credits_purchase_billing_credits_purchase_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /billing/auto-top-up\n  method: get\n  operationId: billing_auto_top_up_get_billing_auto_top_up_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/auto-top-up\n  method: put\n  operationId: billing_auto_top_up_put_billing_auto_top_up_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (32 KB total) ---\n# Full source: https://artifacts.apis.io/goodeye-dev/agentic-access/goodeye-dev-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/goodeye-dev/agentic-access/goodeye-dev-agentic-access.yml
summary_line: 95 operations · 63 acting · 18 human-in-the-loop
tags:
- Skills
- Verifiers
- Private Data
- Enterprise SSO
- Agent-first
---
