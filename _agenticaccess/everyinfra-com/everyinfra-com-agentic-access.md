---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 43
api_specs:
- filename: everyinfra-com-account-api-openapi.yml
  format: yaml
  label: EveryInfra Account API
  slug: everyinfra-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyinfra-com/openapi/everyinfra-com-account-api-openapi.yml
- filename: everyinfra-com-ai-api-openapi.yml
  format: yaml
  label: EveryInfra AI API
  slug: everyinfra-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyinfra-com/openapi/everyinfra-com-ai-api-openapi.yml
- filename: everyinfra-com-availability-api-openapi.yml
  format: yaml
  label: EveryInfra Availability API
  slug: everyinfra-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyinfra-com/openapi/everyinfra-com-availability-api-openapi.yml
- filename: everyinfra-com-captcha-api-openapi.yml
  format: yaml
  label: EveryInfra Captcha API
  slug: everyinfra-com-captcha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyinfra-com/openapi/everyinfra-com-captcha-api-openapi.yml
- filename: everyinfra-com-discovery-api-openapi.yml
  format: yaml
  label: EveryInfra Discovery API
  slug: everyinfra-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyinfra-com/openapi/everyinfra-com-discovery-api-openapi.yml
- filename: everyinfra-com-email-api-openapi.yml
  format: yaml
  label: EveryInfra Email API
  slug: everyinfra-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyinfra-com/openapi/everyinfra-com-email-api-openapi.yml
- filename: everyinfra-com-marketplace-api-openapi.yml
  format: yaml
  label: EveryInfra Marketplace API
  slug: everyinfra-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyinfra-com/openapi/everyinfra-com-marketplace-api-openapi.yml
- filename: everyinfra-com-proxy-api-openapi.yml
  format: yaml
  label: EveryInfra Proxy API
  slug: everyinfra-com-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyinfra-com/openapi/everyinfra-com-proxy-api-openapi.yml
- filename: everyinfra-com-search-api-openapi.yml
  format: yaml
  label: EveryInfra Search API
  slug: everyinfra-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyinfra-com/openapi/everyinfra-com-search-api-openapi.yml
- filename: everyinfra-com-sms-api-openapi.yml
  format: yaml
  label: EveryInfra SMS API
  slug: everyinfra-com-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyinfra-com/openapi/everyinfra-com-sms-api-openapi.yml
- filename: everyinfra-com-social-api-openapi.yml
  format: yaml
  label: EveryInfra Social API
  slug: everyinfra-com-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyinfra-com/openapi/everyinfra-com-social-api-openapi.yml
- filename: everyinfra-com-support-api-openapi.yml
  format: yaml
  label: EveryInfra Support API
  slug: everyinfra-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everyinfra-com/openapi/everyinfra-com-support-api-openapi.yml
consequence_counts:
  physical: 6
  read: 43
  safety-critical: 1
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: EveryInfra Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /portal/api/keys/{key_id}/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/email/batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/email/domains/add
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/email/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/proxy/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/sms/cancel/{order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /portal/api/webhooks/test
operation_count: 68
overview: 'EveryInfra exposes 68 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 43 read, 18 write, 6 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EveryInfra
provider_slug: everyinfra-com
slug: everyinfra-com-agentic-access
source_filename: everyinfra-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/everyinfra-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 68\n  by_action_class:\n    connected: 43\n    acting: 25\n  by_consequence:\n    read: 43\n    write: 18\n    physical: 6\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/market\n  method: get\n  operationId: infraMarketplace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/{family}/{product}\n  method: get\n  operationId: infraMarketProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /api/v1/market/{family}/{product}/{capability}\n  method: get\n  operationId: infraMarketOffering\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/quote\n  method: post\n  operationId: infraMarketQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/market/estimate\n  method: post\n  operationId: infraMarketEstimate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/social\n  method: post\n  operationId: social\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account\n  method: get\n  operationId: account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/social/catalog\n  method: get\n  operationId: socialCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/tools\n\
  \  method: get\n  operationId: searchTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/captcha\n  method: post\n  operationId: solveCaptcha\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/catalog\n  method: get\n  operationId: unifiedCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/captcha/types\n  method: get\n  operationId: captchaTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{job_id}\n\
  \  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/chat/completions\n  method: post\n  operationId: chatCompletions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/social/availability\n  method: get\n  operationId: socialAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/availability/summary\n\
  \  method: get\n  operationId: availabilitySummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/availability\n  method: get\n  operationId: lineAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/social/fields\n  method: get\n  operationId: socialFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sms/catalog\n  method: get\n  operationId: smsCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sms/number\n  method: post\n  operationId: smsNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sms/code/{order_id}\n  method: get\n  operationId: smsCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sms/cancel/{order_id}\n  method: post\n  operationId: smsCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sms/rental/catalog\n  method: get\n  operationId: smsRentalCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sms/rental\n  method: post\n  operationId: smsRental\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sms/rental/{rent_id}\n  method: get\n  operationId: smsRentalMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sms/orders\n  method: get\n  operationId: smsOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proxy/catalog\n  method: get\n  operationId: proxyCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/proxy/order\n  method: post\n  operationId: proxyOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/proxy/order/{order_id}\n  method: get\n  operationId: proxyOrderStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/email/catalog\n  method: get\n  operationId: emailCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/email/usage\n  method: get\n  operationId: emailUsage\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/email/send\n  method: post\n  operationId: emailSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/email/batch\n  method: post\n  operationId: emailBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/email/cancel/{message_id}\n  method:\
  \ post\n  operationId: emailCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/email/{message_id}\n  method: get\n  operationId: emailStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/email/events/{message_id}\n  method: get\n  operationId: emailEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/email/webhook\n  method: put\n  operationId: emailWebhookSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/email/webhook\n  method: get\n  operationId: emailWebhookGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/email/webhook\n  method: delete\n  operationId: emailWebhookDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/email/domains/add\n  method: post\n  operationId: emailDomainAdd\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/api/me\n  method: get\n  operationId: accountSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/api/keys\n  method: get\n  operationId: accountKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/api/keys\n  method: post\n  operationId: accountKeyCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/api/keys/{key_id}/usage\n  method: get\n  operationId: accountKeyUsage\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/api/usage\n  method: get\n  operationId: accountUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/api/quality\n  method: get\n  operationId: accountQuality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/api/logs\n  method: get\n  operationId: accountRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/api/calls\n  method: get\n  operationId: accountCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /portal/api/requests/{request_id}\n  method: get\n  operationId: accountRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/api/billing\n  method: get\n  operationId: accountBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/api/ledger\n  method: get\n  operationId: accountLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/api/ledger/daily\n  method: get\n  operationId: accountLedgerDaily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/api/pricing/monthly-discount\n  method: get\n  operationId: accountMonthlyDiscount\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/api/keys/{key_id}\n  method: patch\n  operationId: accountKeyUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/api/keys/{key_id}\n  method: delete\n  operationId: accountKeyDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/api/keys/{key_id}/disable\n  method: post\n  operationId: accountKeyDisable\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /portal/api/keys/{key_id}/governance\n  method: put\n  operationId: accountKeyLimits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/api/preferences\n  method: get\n  operationId: accountPreferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/api/preferences\n  method: patch\n  operationId: accountPreferencesUpdate\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/api/webhooks\n  method: get\n  operationId: accountWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/api/webhooks\n  method: put\n  operationId: accountWebhookSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/api/webhooks\n  method: delete\n  operationId: accountWebhookDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/api/webhooks/test\n  method: post\n  operationId: accountWebhookTest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/api/webhooks/deliveries\n  method: get\n  operationId: accountWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/support/tickets\n  method: post\n  operationId: supportTicketCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/support/tickets/{ticket_id}\n  method: get\n  operationId: supportTicket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/everyinfra-com/agentic-access/everyinfra-com-agentic-access.yml
summary_line: 68 operations · 25 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Infrastructure
- Data
- Platform
---
