---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 16
api_specs:
- filename: emile-wine-api-keys-api-openapi.yml
  format: yaml
  label: Émile API Keys API
  slug: emile-wine-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-api-keys-api-openapi.yml
- filename: emile-wine-auth-api-openapi.yml
  format: yaml
  label: Émile Auth API
  slug: emile-wine-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-auth-api-openapi.yml
- filename: emile-wine-blog-internal-api-openapi.yml
  format: yaml
  label: Émile Blog internal API
  slug: emile-wine-blog-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-blog-internal-api-openapi.yml
- filename: emile-wine-bottles-api-openapi.yml
  format: yaml
  label: Émile Bottles API
  slug: emile-wine-bottles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-bottles-api-openapi.yml
- filename: emile-wine-cellars-api-openapi.yml
  format: yaml
  label: Émile Cellars API
  slug: emile-wine-cellars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-cellars-api-openapi.yml
- filename: emile-wine-dashboard-internal-api-openapi.yml
  format: yaml
  label: Émile Dashboard internal API
  slug: emile-wine-dashboard-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-dashboard-internal-api-openapi.yml
- filename: emile-wine-health-api-openapi.yml
  format: yaml
  label: Émile Health API
  slug: emile-wine-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-health-api-openapi.yml
- filename: emile-wine-legal-api-openapi.yml
  format: yaml
  label: Émile Legal API
  slug: emile-wine-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-legal-api-openapi.yml
- filename: emile-wine-oauth-api-openapi.yml
  format: yaml
  label: Émile OAuth API
  slug: emile-wine-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-oauth-api-openapi.yml
- filename: emile-wine-profile-api-openapi.yml
  format: yaml
  label: Émile Profile API
  slug: emile-wine-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-profile-api-openapi.yml
- filename: emile-wine-rag-api-openapi.yml
  format: yaml
  label: Émile RAG API
  slug: emile-wine-rag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-rag-api-openapi.yml
- filename: emile-wine-rag-internal-api-openapi.yml
  format: yaml
  label: Émile RAG internal API
  slug: emile-wine-rag-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-rag-internal-api-openapi.yml
- filename: emile-wine-recommendations-api-openapi.yml
  format: yaml
  label: Émile Recommendations API
  slug: emile-wine-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-recommendations-api-openapi.yml
- filename: emile-wine-scan-api-openapi.yml
  format: yaml
  label: Émile Scan API
  slug: emile-wine-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-scan-api-openapi.yml
- filename: emile-wine-wines-api-openapi.yml
  format: yaml
  label: Émile Wines API
  slug: emile-wine-wines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-wines-api-openapi.yml
consequence_counts:
  read: 16
  safety-critical: 2
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Émile Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /me/keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
operation_count: 42
overview: 'Émile exposes 42 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 24 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Émile
provider_slug: emile-wine
slug: emile-wine-agentic-access
source_filename: emile-wine-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-06'\nmethod: generated\nsource: openapi/emile-wine-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 16\n    acting: 26\n  by_consequence:\n    read: 16\n    write: 24\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /wines/search\n  method: get\n  operationId: search_wines_wines_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wines\n  method: post\n  operationId: create_wine_wines_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scan\n  method: post\n  operationId: scan_label_scan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cellars\n  method: get\n  operationId: list_cellars_cellars_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cellars\n  method: post\n  operationId: create_cellar_cellars_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /cellars/{cellar_id}\n  method: patch\n  operationId: update_cellar_cellars__cellar_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cellars/{cellar_id}\n  method: delete\n  operationId: delete_cellar_cellars__cellar_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cellars/{cellar_id}/bottles\n  method: get\n  operationId: list_bottles_cellars__cellar_id__bottles_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cellars/{cellar_id}/bottles\n  method: post\n  operationId: add_bottle_cellars__cellar_id__bottles_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cellars/{cellar_id}/bottles/{bottle_id}\n  method: patch\n  operationId: update_bottle_cellars__cellar_id__bottles__bottle_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cellars/{cellar_id}/bottles/{bottle_id}\n  method: delete\n  operationId: delete_bottle_cellars__cellar_id__bottles__bottle_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cellars/{cellar_id}/bottles/{bottle_id}/photo\n  method: post\n  operationId: upload_location_photo_cellars__cellar_id__bottles__bottle_id__photo_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recommendations\n  method: post\n  operationId: recommend_recommendations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/profile\n  method: get\n  operationId: get_profile_me_profile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/profile\n  method: patch\n  operationId: patch_profile_me_profile_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/account\n  method: delete\n  operationId: delete_account_me_account_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /me/keys\n  method: post\n  operationId: create_key_me_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/keys\n  method: get\n  operationId: list_keys_me_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/keys/{key_id}\n  method: delete\n  operationId: revoke_key_me_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\
  - path: /me/bottles:batch\n  method: post\n  operationId: batch_create_bottles_me_bottles_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/scan:batch\n  method: post\n  operationId: scan_batch_me_scan_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /privacy\n  method: get\n  operationId: privacy_policy_privacy_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms\n  method: get\n  operationId:\
  \ terms_of_service_terms_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/callback\n  method: get\n  operationId: auth_callback_auth_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: get\n  operationId: authorize_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize/grant\n  method: post\n  operationId: authorize_grant_oauth_authorize_grant_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /oauth/token\n  method: post\n  operationId: token_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/revoke\n  method: post\n  operationId: revoke_oauth_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /oauth/introspect\n  method: post\n  operationId: introspect_oauth_introspect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/clients/{client_id}\n  method: get\n  operationId: get_client_public_oauth_clients__client_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register\n  method: post\n  operationId: register_oauth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/search\n  method: post\n  operationId: search_knowledge_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /internal/knowledge/search\n  method: post\n  operationId: internal_search_internal_knowledge_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/knowledge/search_grounded\n  method: post\n  operationId: internal_search_grounded_internal_knowledge_search_grounded_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/knowledge/bulk_insert\n  method: post\n  operationId: bulk_insert_internal_knowledge_bulk_insert_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/knowledge/by_source/{source}\n  method: delete\n  operationId: delete_by_source_internal_knowledge_by_source__source__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/blog/render\n  method: post\n  operationId: render_blog_article_internal_blog_render_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /internal/dashboard\n  method: get\n  operationId: dashboard_internal_dashboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: head\n  operationId: health_health_head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: oauth_authorization_server_metadata__well_known_oauth_authorization_server_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n\
  \  method: get\n  operationId: oauth_protected_resource_metadata__well_known_oauth_protected_resource_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/emile-wine/agentic-access/emile-wine-agentic-access.yml
summary_line: 42 operations · 26 acting · 2 human-in-the-loop
tags:
- Wine
- iOS
- Artificial Intelligence
- Privacy
- French
---
