---
acting_count: 43
action_class_counts:
  acting: 43
  connected: 42
api_specs:
- filename: hail-so-agents-api-openapi.yml
  format: yaml
  label: Hail Agents API
  slug: hail-so-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-agents-api-openapi.yml
- filename: hail-so-calls-api-openapi.yml
  format: yaml
  label: Hail Calls API
  slug: hail-so-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-calls-api-openapi.yml
- filename: hail-so-contacts-api-openapi.yml
  format: yaml
  label: Hail Contacts API
  slug: hail-so-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-contacts-api-openapi.yml
- filename: hail-so-email-attachments-api-openapi.yml
  format: yaml
  label: Hail Email Attachments API
  slug: hail-so-email-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-email-attachments-api-openapi.yml
- filename: hail-so-email-domains-api-openapi.yml
  format: yaml
  label: Hail Email Domains API
  slug: hail-so-email-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-email-domains-api-openapi.yml
- filename: hail-so-emails-api-openapi.yml
  format: yaml
  label: Hail Emails API
  slug: hail-so-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-emails-api-openapi.yml
- filename: hail-so-events-api-openapi.yml
  format: yaml
  label: Hail Events API
  slug: hail-so-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-events-api-openapi.yml
- filename: hail-so-forward-targets-api-openapi.yml
  format: yaml
  label: Hail Forward Targets API
  slug: hail-so-forward-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-forward-targets-api-openapi.yml
- filename: hail-so-healthz-api-openapi.yml
  format: yaml
  label: Hail Healthz API
  slug: hail-so-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-healthz-api-openapi.yml
- filename: hail-so-numbers-api-openapi.yml
  format: yaml
  label: Hail Numbers API
  slug: hail-so-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-numbers-api-openapi.yml
- filename: hail-so-providers-api-openapi.yml
  format: yaml
  label: Hail Providers API
  slug: hail-so-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-providers-api-openapi.yml
- filename: hail-so-sms-api-openapi.yml
  format: yaml
  label: Hail Sms API
  slug: hail-so-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-sms-api-openapi.yml
- filename: hail-so-unsubscribe-api-openapi.yml
  format: yaml
  label: Hail Unsubscribe API
  slug: hail-so-unsubscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-unsubscribe-api-openapi.yml
- filename: hail-so-uploads-api-openapi.yml
  format: yaml
  label: Hail Uploads API
  slug: hail-so-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-uploads-api-openapi.yml
- filename: hail-so-verifications-api-openapi.yml
  format: yaml
  label: Hail Verifications API
  slug: hail-so-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-verifications-api-openapi.yml
- filename: hail-so-webhooks-api-openapi.yml
  format: yaml
  label: Hail Webhooks API
  slug: hail-so-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-webhooks-api-openapi.yml
- filename: hail-so-whoami-api-openapi.yml
  format: yaml
  label: Hail Whoami API
  slug: hail-so-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hail-so/openapi/hail-so-whoami-api-openapi.yml
consequence_counts:
  read: 42
  write: 43
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hail Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 85
overview: 'Hail exposes 85 API operations that an AI agent could call, of which 43 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read and 43 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hail
provider_slug: hail-so
slug: hail-so-agentic-access
source_filename: hail-so-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hail-so-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 85\n  by_action_class:\n    acting: 43\n    connected: 42\n  by_consequence:\n    write: 43\n    read: 42\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/agents\n  method: post\n  operationId: create_agent_v1_agents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents\n  method: get\n  operationId: list_agents_v1_agents_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}\n  method: get\n  operationId: get_agent_v1_agents__agent_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}\n  method: patch\n  operationId: update_agent_v1_agents__agent_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}\n  method: delete\n  operationId: delete_agent_v1_agents__agent_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls\n  method: post\n  operationId: create_call_v1_calls_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls\n  method: get\n  operationId: list_calls_v1_calls_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{call_id}\n  method: get\n  operationId: get_call_v1_calls__call_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls/{call_id}/recording\n  method: get\n  operationId: get_recording_v1_calls__call_id__recording_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-attachments\n  method: post\n  operationId: upload_email_attachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads\n  method: post\n  operationId: create_file_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{upload_id}\n  method: put\n  operationId: put_file_upload\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/emails\n  method: post\n  operationId: create_email_v1_emails_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/emails\n  method: get\n  operationId: list_emails_v1_emails_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails/{email_id}/events\n  method: get\n  operationId: list_email_events_v1_emails__email_id__events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails/stats\n  method: get\n  operationId: get_email_stats_v1_emails_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails/suppressions\n  method: get\n  operationId: list_email_suppressions_v1_emails_suppressions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails/suppressions/{address}\n  method: delete\n  operationId: delete_email_suppression_v1_emails_suppressions__address__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/emails/{email_id}\n\
  \  method: get\n  operationId: get_email_v1_emails__email_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails/{email_id}/raw\n  method: get\n  operationId: get_email_raw_v1_emails__email_id__raw_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails/{email_id}/attachments/{attachment_id}\n  method: get\n  operationId: get_email_attachment_v1_emails__email_id__attachments__attachment_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: list_events_v1_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/email-domains\n  method: post\n  operationId: create_email_domain_v1_email_domains_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email-domains\n  method: get\n  operationId: list_email_domains_v1_email_domains_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-domains/check-domain\n  method: get\n  operationId: check_domain_v1_email_domains_check_domain_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-domains/{domain_id}\n  method: get\n  operationId: get_email_domain_v1_email_domains__domain_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-domains/{domain_id}\n  method: patch\n  operationId: patch_email_domain_v1_email_domains__domain_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email-domains/{domain_id}\n  method: delete\n  operationId: delete_email_domain_v1_email_domains__domain_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email-domains/{domain_id}/dns-check\n\
  \  method: get\n  operationId: dns_check_email_domain_v1_email_domains__domain_id__dns_check_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-domains/{domain_id}/verify\n  method: post\n  operationId: verify_email_domain_v1_email_domains__domain_id__verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forward-targets\n  method: get\n  operationId: list_forward_targets_v1_forward_targets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forward-targets/{address}/resend\n  method: post\n  operationId: resend_forward_confirm_v1_forward_targets__address__resend_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers\n  method: post\n  operationId: acquire_number_v1_numbers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers\n  method: get\n  operationId: list_numbers_v1_numbers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{number_id}\n  method: delete\n  operationId: release_number_v1_numbers__number_id__delete\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{number_id}\n  method: patch\n  operationId: route_number_v1_numbers__number_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/{number_id}\n  method: get\n  operationId: get_number_v1_numbers__number_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/regions\n  method: get\n  operationId: list_number_regions_v1_numbers_regions_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/options\n  method: get\n  operationId: get_number_options_v1_numbers_options_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/numbers/{number_id}/enable-sms\n  method: post\n  operationId: enable_sms_v1_numbers__number_id__enable_sms_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/numbers/quotes\n  method: post\n  operationId: quote_numbers_v1_numbers_quotes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: post\n  operationId: create_subscription_v1_webhooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: list_subscriptions_v1_webhooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/event-types\n  method: get\n  operationId: list_event_types_v1_webhooks_event_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/webhooks/{sub_id}\n  method: get\n  operationId: get_subscription_v1_webhooks__sub_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{sub_id}\n  method: patch\n  operationId: patch_subscription_v1_webhooks__sub_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{sub_id}\n  method: delete\n  operationId: delete_subscription_v1_webhooks__sub_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /v1/webhooks/{sub_id}/rotate-secret\n  method: post\n  operationId: rotate_secret_v1_webhooks__sub_id__rotate_secret_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{sub_id}/deliveries\n  method: get\n  operationId: list_deliveries_v1_webhooks__sub_id__deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{sub_id}/deliveries/{delivery_id}/redeliver\n  method: post\n  operationId: redeliver_v1_webhooks__sub_id__deliveries__delivery_id__redeliver_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/unsubscribe\n  method: post\n  operationId: unsubscribe_v1_unsubscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/unsubscribe\n  method: get\n  operationId: unsubscribe_v1_unsubscribe_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sms\n  method: post\n  operationId: create_sms_v1_sms_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sms\n  method: get\n  operationId: list_sms_v1_sms_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sms/suppressions\n  method: get\n  operationId: list_sms_suppressions_v1_sms_suppressions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sms/suppressions/{number}\n  method: delete\n  operationId: delete_sms_suppression_v1_sms_suppressions__number__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sms/sender-id\n\
  \  method: get\n  operationId: get_sender_id_v1_sms_sender_id_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sms/sender-id\n  method: patch\n  operationId: patch_sender_id_v1_sms_sender_id_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sms/{sms_id}\n  method: get\n  operationId: get_sms_v1_sms__sms_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts\n  method: get\n  operationId: list_contacts_v1_contacts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts\n  method: post\n  operationId: create_contact_v1_contacts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}\n  method: patch\n  operationId: patch_contact_v1_contacts__contact_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contacts/{contact_id}\n  method: delete\n  operationId: delete_contact_v1_contacts__contact_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{user_id}/phone\n  method: put\n  operationId: put_member_phone_v1_members__user_id__phone_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{user_id}/phone\n  method: delete\n  operationId: delete_member_phone_v1_members__user_id__phone_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/whoami\n\
  \  method: get\n  operationId: get_whoami_v1_whoami_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers\n  method: get\n  operationId: list_providers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{layer}\n  method: put\n  operationId: upsert_provider\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/providers/{layer}/{provider}\n  method: delete\n  operationId: delete_provider\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/providers/{layer}/activate\n  method: post\n  operationId: activate_provider\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/providers/{layer}/validate\n  method: post\n  operationId: validate_provider\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/sms/evidence\n  method: post\n  operationId: upload_sms_evidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/sms/evidence/{organization_id}/{token}\n  method: get\n  operationId: get_sms_evidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/sms/evidence/{organization_id}/{token}\n  method: delete\n  operationId: delete_sms_evidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/requirements\n  method: get\n  operationId: get_verification_requirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/verifications/sms/preview\n  method: post\n  operationId: preview_sms_application\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications\n  method: post\n  operationId: create_verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications\n  method: get\n  operationId: list_verifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/check\n  method: post\n  operationId: check_verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}\n  method: get\n  operationId: get_verification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/{verification_id}\n  method: delete\n  operationId: cancel_verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}/application\n  method: get\n  operationId: get_verification_application\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verifications/{verification_id}/application\n  method: patch\n  operationId: amend_sms_application\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verifications/{verification_id}/confirm\n  method: post\n  operationId: confirm_verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hail-so/agentic-access/hail-so-agentic-access.yml
summary_line: 85 operations · 43 acting
tags:
- Artificial Intelligence
- Communications
- Phone
- SMS
- Email
---
