---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 27
api_specs:
- filename: justdomain-ai-attribution-api-openapi.yml
  format: yaml
  label: Just Domain Attribution API
  slug: justdomain-ai-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-attribution-api-openapi.yml
- filename: justdomain-ai-billing-api-openapi.yml
  format: yaml
  label: Just Domain Billing API
  slug: justdomain-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-billing-api-openapi.yml
- filename: justdomain-ai-buy-domain-api-openapi.yml
  format: yaml
  label: Just Domain Buy Domain API
  slug: justdomain-ai-buy-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-buy-domain-api-openapi.yml
- filename: justdomain-ai-email-verification-api-openapi.yml
  format: yaml
  label: Just Domain Email Verification API
  slug: justdomain-ai-email-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-email-verification-api-openapi.yml
- filename: justdomain-ai-healthz-api-openapi.yml
  format: yaml
  label: Just Domain Healthz API
  slug: justdomain-ai-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-healthz-api-openapi.yml
- filename: justdomain-ai-llms-txt-api-openapi.yml
  format: yaml
  label: Just Domain Llms.txt API
  slug: justdomain-ai-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-llms-txt-api-openapi.yml
- filename: justdomain-ai-orders-api-openapi.yml
  format: yaml
  label: Just Domain Orders API
  slug: justdomain-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-orders-api-openapi.yml
- filename: justdomain-ai-readyz-api-openapi.yml
  format: yaml
  label: Just Domain Readyz API
  slug: justdomain-ai-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-readyz-api-openapi.yml
- filename: justdomain-ai-robots-txt-api-openapi.yml
  format: yaml
  label: Just Domain Robots.txt API
  slug: justdomain-ai-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-robots-txt-api-openapi.yml
- filename: justdomain-ai-search-api-openapi.yml
  format: yaml
  label: Just Domain Search API
  slug: justdomain-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-search-api-openapi.yml
- filename: justdomain-ai-tlds-api-openapi.yml
  format: yaml
  label: Just Domain Tlds API
  slug: justdomain-ai-tlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-tlds-api-openapi.yml
- filename: justdomain-ai-transfer-api-openapi.yml
  format: yaml
  label: Just Domain Transfer API
  slug: justdomain-ai-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-transfer-api-openapi.yml
- filename: justdomain-ai-transfer-in-api-openapi.yml
  format: yaml
  label: Just Domain Transfer In API
  slug: justdomain-ai-transfer-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-transfer-in-api-openapi.yml
- filename: justdomain-ai-well-known-api-openapi.yml
  format: yaml
  label: Just Domain .well Known API
  slug: justdomain-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-well-known-api-openapi.yml
consequence_counts:
  physical: 19
  read: 27
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Just Domain Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/{order_id}/auth-code
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/orders/{order_id}/auto-renew
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/{order_id}/dns
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/orders/{order_id}/dns
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/orders/{order_id}/dns
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/orders/{order_id}/lock
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/orders/{order_id}/nameservers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/orders/{order_id}/registrant
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/{order_id}/renew
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/{order_id}/renewal-price/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/{order_id}/renewal-price/decline
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/{order_id}/resend-verification
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/{order_id}/retry-registration
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/{order_id}/transfer/approve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/orders/{order_id}/whois-privacy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/transfer-in
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/transfer-in/queue
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/transfer/dns-snapshot
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/transfer/precheck
operation_count: 55
overview: 'Just Domain exposes 55 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 9 write, and 19 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Just Domain
provider_slug: justdomain-ai
slug: justdomain-ai-agentic-access
source_filename: justdomain-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/mcp-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 55\n  by_action_class:\n    connected: 27\n    acting: 28\n  by_consequence:\n    read: 27\n    physical: 19\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: readyz_readyz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openai-apps-challenge\n\
  \  method: get\n  operationId: openai_apps_challenge__well_known_openai_apps_challenge_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: mcp_server_card__well_known_mcp_server_card_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-skills/index.json\n  method: get\n  operationId: agent_skills_index__well_known_agent_skills_index_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-skills/{skill}/{path}\n  method: get\n  operationId: agent_skill_file__well_known_agent_skills__skill___path__get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  operationId: robots_txt_robots_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llms_txt_llms_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: well_known_mcp_alias__well_known_mcp_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp\n  method: get\n  operationId: well_known_mcp_alias__well_known_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /.well-known/glama.json\n  method: get\n  operationId: glama_claim__well_known_glama_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: get_search_api_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/healthz\n  method: get\n  operationId: healthz_v1_api_v1_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transfer/precheck\n  method: post\n  operationId: post_transfer_precheck_api_transfer_precheck_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transfer/precheck\n  method: get\n  operationId: get_transfer_precheck_api_transfer_precheck_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transfer/dns-snapshot\n  method: post\n  operationId: post_transfer_dns_snapshot_api_transfer_dns_snapshot_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transfer-in\n  method: post\n  operationId: post_transfer_in_api_transfer_in_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transfer-in/dns-plans\n  method: get\n  operationId: get_transfer_dns_plans_api_transfer_in_dns_plans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transfer-in/{order_id}\n  method: get\n  operationId: get_transfer_in_api_transfer_in__order_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transfer-in/queue\n  method: post\n  operationId: post_transfer_in_queue_api_transfer_in_queue_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tlds\n  method: get\n  operationId: get_tld_catalog_api_v1_tlds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tlds/{tld}/requirements.schema.json\n  method: get\n  operationId: get_tld_requirements_schema_api_v1_tlds__tld__requirements_schema_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/attribution/landing\n  method: post\n  operationId: post_landing_api_attribution_landing_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buy-domain\n  method: post\n  operationId: post_buy_domain_api_buy_domain_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders\n  method: get\n  operationId: list_my_orders_api_orders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{order_id}\n  method: get\n  operationId: get_order_status_api_orders__order_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{order_id}/detail\n  method: get\n  operationId: get_order_detail_api_orders__order_id__detail_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{order_id}/nameservers\n  method: patch\n  operationId: patch_nameservers_api_orders__order_id__nameservers_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_id}/whois-privacy\n  method: patch\n  operationId: patch_whois_privacy_api_orders__order_id__whois_privacy_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_id}/registrant\n  method: patch\n  operationId: patch_registrant_api_orders__order_id__registrant_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_id}/retry-registration\n  method: post\n  operationId: retry_registration_api_orders__order_id__retry_registration_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_id}/renewal-quote\n  method: get\n  operationId: get_renewal_quote_api_orders__order_id__renewal_quote_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{order_id}/renew\n  method: post\n  operationId: start_renewal_for_order_api_orders__order_id__renew_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_id}/renewal\n  method: get\n\
  \  operationId: get_renewal_status_api_orders__order_id__renewal_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{order_id}/renewal-price\n  method: get\n  operationId: get_renewal_price_change_api_orders__order_id__renewal_price_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{order_id}/renewal-price/confirm\n  method: post\n  operationId: post_confirm_renewal_price_api_orders__order_id__renewal_price_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /api/orders/{order_id}/renewal-price/decline\n  method: post\n  operationId: post_decline_renewal_price_api_orders__order_id__renewal_price_decline_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_id}/auto-renew\n  method: patch\n  operationId: patch_auto_renew_api_orders__order_id__auto_renew_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/portal-session\n  method:\
  \ post\n  operationId: post_billing_portal_session_api_billing_portal_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_id}/dns\n  method: get\n  operationId: list_dns_records_api_orders__order_id__dns_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{order_id}/dns\n  method: post\n  operationId: add_dns_record_api_orders__order_id__dns_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_id}/dns\n  method: put\n  operationId: edit_dns_record_api_orders__order_id__dns_put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_id}/dns\n  method: delete\n  operationId: delete_dns_record_api_orders__order_id__dns_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_id}/dns-export\n\
  \  method: get\n  operationId: export_dns_records_api_orders__order_id__dns_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{order_id}/lock\n  method: get\n  operationId: get_transfer_lock_api_orders__order_id__lock_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{order_id}/lock\n  method: patch\n  operationId: patch_transfer_lock_api_orders__order_id__lock_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_id}/auth-code\n  method:\
  \ post\n  operationId: post_auth_code_api_orders__order_id__auth_code_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_id}/transfer/approve\n  method: post\n  operationId: post_transfer_decision_api_orders__order_id__transfer_approve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/email-verification/confirm\n  method: post\n  operationId: confirm_email_api_email_verification_confirm_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/email-verification/result\n  method: post\n  operationId: read_confirm_result_api_email_verification_result_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/email-verification/signin\n  method: post\n  operationId: redeem_signin_api_email_verification_signin_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/email-verification/resend\n  method: post\n  operationId: resend_by_grant_api_email_verification_resend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/email-verification/reminder-view\n  method: post\n  operationId: reminder_view_api_email_verification_reminder_view_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/email-verification/reminder-resend\n  method: post\n  operationId: reminder_resend_api_email_verification_reminder_resend_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_id}/resend-verification\n  method: post\n  operationId: owner_resend_api_orders__order_id__resend_verification_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/justdomain-ai/agentic-access/justdomain-ai-agentic-access.yml
summary_line: 55 operations · 28 acting
tags:
- Company
- Domain
- Registrar
- Artificial Intelligence
- DNS
- WHOIS
---
