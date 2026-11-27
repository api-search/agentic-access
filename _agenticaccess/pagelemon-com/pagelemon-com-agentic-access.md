---
acting_count: 201
action_class_counts:
  acting: 201
  connected: 132
api_specs:
- filename: pagelemon-com-account-api-openapi.yml
  format: yaml
  label: Page Lemon Account API
  slug: pagelemon-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-account-api-openapi.yml
- filename: pagelemon-com-automations-api-openapi.yml
  format: yaml
  label: Page Lemon Automations API
  slug: pagelemon-com-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-automations-api-openapi.yml
- filename: pagelemon-com-bookings-api-openapi.yml
  format: yaml
  label: Page Lemon Bookings API
  slug: pagelemon-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-bookings-api-openapi.yml
- filename: pagelemon-com-lists-api-openapi.yml
  format: yaml
  label: Page Lemon Lists API
  slug: pagelemon-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-lists-api-openapi.yml
- filename: pagelemon-com-pages-api-openapi.yml
  format: yaml
  label: Page Lemon Pages API
  slug: pagelemon-com-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-pages-api-openapi.yml
- filename: pagelemon-com-payments-api-openapi.yml
  format: yaml
  label: Page Lemon Payments API
  slug: pagelemon-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-payments-api-openapi.yml
- filename: pagelemon-com-platform-api-openapi.yml
  format: yaml
  label: Page Lemon Platform API
  slug: pagelemon-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-platform-api-openapi.yml
- filename: pagelemon-com-rules-api-openapi.yml
  format: yaml
  label: Page Lemon Rules API
  slug: pagelemon-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-rules-api-openapi.yml
- filename: pagelemon-com-sign-in-api-openapi.yml
  format: yaml
  label: Page Lemon Sign In API
  slug: pagelemon-com-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-sign-in-api-openapi.yml
- filename: pagelemon-com-views-api-openapi.yml
  format: yaml
  label: Page Lemon Views API
  slug: pagelemon-com-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagelemon-com/openapi/pagelemon-com-views-api-openapi.yml
consequence_counts:
  physical: 38
  read: 132
  safety-critical: 10
  write: 153
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 10
kind: agentic-access
layout: agentic-access
method: generated
name: Page Lemon Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v2/api-keys/{api_key}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/sites/{site}/bookings/{booking}:change-email
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/sites/{site}/calendar-feed:rotate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v2/sites/{site}/github
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v2/sites/{site}/me/push-token
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/sites/{site}/membership-plans/{membership_plan}:archive
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/sites/{site}/staff/{staff}/calendar-link
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v2/sites/{site}/store-products/{store_product}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/sites/{site}/users:remove
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v2/upload-links/{upload_link}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v2/sites/{site}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v2/sites/{site}/access
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sites/{site}/announcements
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sites/{site}/automations/{automation}:test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sites/{site}/bookings/{booking}:cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sites/{site}/bookings/{booking}:decline
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sites/{site}/checkouts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v2/sites/{site}/items/{item}/files/{file}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sites/{site}/lists/{list}/items:sort
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sites/{site}/lists/{list}/replies:send-test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v2/sites/{site}/me
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sites/{site}/me/bookings/{booking}:cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sites/{site}/me/events
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sites/{site}/me/memberships/{membership}:cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sites/{site}/me/memberships/{membership}:open-billing-portal
operation_count: 333
overview: 'Page Lemon exposes 333 API operations that an AI agent could call, of which 201 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 132 read, 153 write, 38 physical, and 10 safety-critical.


  10 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Page Lemon
provider_slug: pagelemon-com
slug: pagelemon-com-agentic-access
source_filename: pagelemon-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/pagelemon-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 333\n  by_action_class:\n    acting: 201\n    connected: 132\n  by_consequence:\n    write: 153\n    read: 132\n    safety-critical: 10\n    physical: 38\n  human_in_the_loop_required: 10\noperations:\n- path: /v2/account/exports\n  method: post\n  operationId: create_export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/analytics/overview\n  method:\
  \ get\n  operationId: get_analytics_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/api-keys\n  method: get\n  operationId: list_api_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/api-keys/{api_key}\n  method: delete\n  operationId: delete_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - read\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/approvals\n  method: get\n  operationId: list_approvals\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/approvals/{approval}\n  method: get\n  operationId: get_approval\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/entry-counts\n  method: get\n  operationId: get_entry_counts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/find-domain\n  method: get\n  operationId: get_domain_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/inbox\n  method: get\n  operationId: list_inbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/inbox-counts\n  method: get\n  operationId: get_inbox_counts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/me\n  method: get\n  operationId: get_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/notifications\n  method: get\n  operationId: get_notification_settings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/notifications\n  method: patch\n  operationId: update_notification_settings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/recently-deleted-sites\n  method: get\n  operationId: list_recently_deleted_sites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites\n  method: get\n  operationId: list_sites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites\n  method: post\n  operationId: create_site\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v2/sites/{site}\n  method: get\n  operationId: get_site\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}\n  method: patch\n  operationId: update_site\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}\n  method: delete\n  operationId: delete_site\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/ab-tests\n  method: get\n  operationId: list_ab_tests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/ab-tests\n  method: post\n  operationId: create_ab_test\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - deploy\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/ab-tests/{test}\n  method: get\n  operationId: get_ab_test\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/ab-tests/{test}\n\
  \  method: delete\n  operationId: delete_ab_test\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - deploy\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/ab-tests/{test}:end\n  method: post\n  operationId: end_ab_test\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - deploy\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/access\n  method: get\n  operationId: get_site_access\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v2/sites/{site}/access\n  method: put\n  operationId: save_site_access\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/access-rules\n  method: get\n  operationId: list_access_rules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/access-rules\n  method: post\n  operationId: create_access_rule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/access-rules/{access_rule}\n  method: delete\n  operationId: delete_access_rule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/access-summary\n  method: get\n  operationId: get_access_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/access:preview\n  method: post\n  operationId: preview_access\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v2/sites/{site}/activity\n  method: get\n  operationId: list_activity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/ai\n  method: get\n  operationId: get_ai_settings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/ai-read-grants\n  method: get\n  operationId: list_ai_read_grants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/ai-read-grants\n  method: post\n  operationId: create_ai_read_grant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - data\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/ai-read-grants/{grant}:end\n  method: post\n  operationId: end_ai_read_grant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/ai/prompts/{prompt}\n  method: put\n  operationId: save_ai_prompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/ai/prompts/{prompt}:try\n\
  \  method: post\n  operationId: try_ai_prompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/ai/stats\n  method: get\n  operationId: get_ai_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/analytics\n  method: get\n  operationId: get_site_analytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/analytics/active-users\n  method: get\n  operationId: get_analytics_active_users\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/analytics/apps\n  method: get\n  operationId: get_analytics_apps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/analytics/contacts\n  method: get\n  operationId: get_analytics_contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/analytics/event-labels/{event_label}\n  method: put\n  operationId: set_event_label\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/analytics/event-labels/{event_label}\n  method: delete\n  operationId: delete_event_label\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/analytics/export\n  method: get\n  operationId: get_analytics_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/analytics/focus\n  method: get\n  operationId: get_analytics_focus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v2/sites/{site}/analytics/funnels\n  method: get\n  operationId: get_funnels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/analytics/funnels\n  method: post\n  operationId: create_funnel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/analytics/funnels/{funnel}\n  method: delete\n  operationId: delete_funnel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/analytics/links\n  method: get\n  operationId: get_tracking_links\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/analytics/links\n  method: post\n  operationId: create_tracking_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/analytics/links/{link}\n  method: delete\n  operationId: delete_tracking_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/analytics/recent\n  method: get\n  operationId: get_recent_activity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/analytics/retention\n  method: get\n  operationId: get_analytics_retention\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/analytics/settings\n  method: patch\n  operationId: update_analytics_settings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/announcements\n  method: post\n  operationId: create_announcement\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/approvals/{approval}\n  method: get\n  operationId: get_publish_approval\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/approvals/{approval}/files/{file}\n  method: get\n  operationId: get_publish_approval_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/automations\n  method: get\n  operationId: list_automations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/automations\n  method: post\n  operationId: create_automation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/automations/{automation}\n  method: patch\n  operationId: update_automation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/automations/{automation}\n  method: delete\n  operationId: delete_automation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/automations/{automation}/runs\n  method: get\n  operationId: list_automation_runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/automations/{automation}:test\n  method: post\n  operationId: test_automation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/backup-settings\n  method: put\n  operationId: save_backup_settings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/backups\n  method: get\n  operationId: list_backups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/backups\n  method: post\n  operationId: create_backup\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/backups/{backup}:restore\n  method: post\n  operationId: restore_backup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/booking-series\n  method: post\n  operationId: create_booking_series\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - data\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/bookings\n  method: get\n  operationId: list_bookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/bookings\n  method: post\n  operationId: create_booking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - data\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/bookings/owner-columns\n  method: put\n  operationId: save_booking_owner_columns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - data\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/bookings/{booking}\n  method: get\n  operationId: get_booking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - data\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/bookings/{booking}:cancel\n  method: post\n  operationId: cancel_booking\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - data\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/bookings/{booking}:cancel-series\n  method: post\n  operationId: cancel_booking_series\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - data\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/bookings/{booking}:change-email\n  method: post\n  operationId: change_booking_email\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - data\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/sites/{site}/bookings/{booking}:complete\n  method: post\n  operationId: complete_booking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - data\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/bookings/{booking}:confirm\n  method: post\n  operationId: confirm_booking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - data\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/bookings/{booking}:decline\n  method: post\n  operationId: decline_booking\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - data\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/bookings/{booking}:no-show\n\
  \  method: post\n  operationId: mark_booking_no_show\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - data\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/bookings/{booking}:reschedule\n  method: post\n  operationId: reschedule_booking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - data\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/bookings:export\n  method: post\n  operationId: export_bookings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/bookings:update-owner\n  method: post\n  operationId: update_bookings_owner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - data\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/calendar-connections\n  method: get\n  operationId: list_calendar_connections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/calendar-connections/{connection}\n  method: delete\n  operationId: delete_calendar_connection\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/calendar-feed:rotate\n  method: post\n  operationId: rotate_calendar_feed\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/sites/{site}/calendar-links:complete\n  method: post\n  operationId: complete_staff_calendar_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/calendar-links:show\n  method: post\n  operationId: show_staff_calendar_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/calendar-links:start\n  method: post\n  operationId: start_staff_calendar_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/card-picture\n  method: get\n  operationId: get_site_card_picture\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/card-picture\n  method: put\n  operationId: set_site_card_picture\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/card-picture\n  method: delete\n  operationId: remove_site_card_picture\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/checkouts\n  method: post\n  operationId: create_checkout\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/checkouts/{checkout}:go\n  method: get\n  operationId: go_to_checkout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/checks\n  method: post\n  operationId: request_site_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - deploy\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/checks/latest\n  method: get\n  operationId:\
  \ get_latest_site_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/clients\n  method: get\n  operationId: list_clients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sites/{site}/clients\n  method: post\n  operationId: create_client\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sites/{site}/clients/{client}\n  method: patch\n  operationId: update_client\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (108 KB total) ---\n# Full source: https://artifacts.apis.io/pagelemon-com/agentic-access/pagelemon-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/pagelemon-com/agentic-access/pagelemon-com-agentic-access.yml
summary_line: 333 operations · 201 acting · 10 human-in-the-loop
tags:
- Website Builder
- Booking
- Payments
- Integration
- Developers
---
