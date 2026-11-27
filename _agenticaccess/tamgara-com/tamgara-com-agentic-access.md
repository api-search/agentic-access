---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 9
api_specs:
- filename: tamgara-com-account-api-openapi.yml
  format: yaml
  label: Tamgara Account API
  slug: tamgara-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-account-api-openapi.yml
- filename: tamgara-com-categories-api-openapi.yml
  format: yaml
  label: Tamgara Categories API
  slug: tamgara-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-categories-api-openapi.yml
- filename: tamgara-com-info-api-openapi.yml
  format: yaml
  label: Tamgara Info API
  slug: tamgara-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-info-api-openapi.yml
- filename: tamgara-com-languages-api-openapi.yml
  format: yaml
  label: Tamgara Languages API
  slug: tamgara-com-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-languages-api-openapi.yml
- filename: tamgara-com-locales-api-openapi.yml
  format: yaml
  label: Tamgara Locales API
  slug: tamgara-com-locales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-locales-api-openapi.yml
- filename: tamgara-com-providers-api-openapi.yml
  format: yaml
  label: Tamgara Providers API
  slug: tamgara-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-providers-api-openapi.yml
- filename: tamgara-com-templates-api-openapi.yml
  format: yaml
  label: Tamgara Templates API
  slug: tamgara-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-templates-api-openapi.yml
- filename: tamgara-com-tools-api-openapi.yml
  format: yaml
  label: Tamgara Tools API
  slug: tamgara-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamgara-com/openapi/tamgara-com-tools-api-openapi.yml
consequence_counts:
  physical: 6
  read: 9
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tamgara Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/brief_confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/brief_create_checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/envelope_send_invite
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/fax_confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/fax_create_checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tools/fax_status
operation_count: 35
overview: 'Tamgara exposes 35 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 20 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tamgara
provider_slug: tamgara-com
slug: tamgara-com-agentic-access
source_filename: tamgara-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tamgara-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    acting: 26\n    connected: 9\n  by_consequence:\n    write: 20\n    physical: 6\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /tools/fax_countries\n  method: post\n  operationId: fax_countries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/fax_ping\n  method: post\n  operationId: fax_ping\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/fax_quote\n  method: post\n  operationId: fax_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/fax_create_checkout\n  method: post\n  operationId: fax_create_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /tools/fax_confirm\n  method: post\n  operationId: fax_confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/fax_status\n  method: post\n  operationId: fax_status\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/brief_ping\n  method: post\n  operationId: brief_ping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/brief_quote\n  method: post\n  operationId: brief_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/brief_create_checkout\n  method: post\n  operationId: brief_create_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/brief_confirm\n  method: post\n  operationId: brief_confirm\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/brief_status\n  method: post\n  operationId: brief_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/brief_cancel\n  method: post\n  operationId: brief_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /tools/envelope_create\n  method: post\n  operationId: envelope_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/envelope_status\n  method: post\n  operationId: envelope_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/envelope_send_invite\n  method: post\n  operationId: envelope_send_invite\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/envelope_void\n  method: post\n  operationId: envelope_void\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/envelope_upload_final\n  method: post\n  operationId: envelope_upload_final\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/inspect_pdf\n  method: post\n  operationId: inspect_pdf\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/fill_pdf\n  method: post\n  operationId: fill_pdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/pdf_from_images\n  method: post\n  operationId: pdf_from_images\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/add_cover_page\n  method: post\n  operationId:\
  \ add_cover_page\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/apply_scan_answers\n  method: post\n  operationId: apply_scan_answers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/account_balance\n  method: post\n  operationId: account_balance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /tools/account_topup\n  method: post\n  operationId: account_topup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /info\n  method: get\n  operationId: getInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/topup\n  method: post\n  operationId: topupAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /languages\n  method: get\n  operationId: listLanguages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /locales\n  method: get\n  operationId: listLocales\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates\n  method: get\n  operationId: searchTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{slug}\n  method: get\n\
  \  operationId: getTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{slug}/fill\n  method: post\n  operationId: fillTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /providers\n  method: get\n  operationId: listProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers/{country}/{id}\n  method: get\n  operationId: getProvider\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tamgara-com/agentic-access/tamgara-com-agentic-access.yml
summary_line: 35 operations · 26 acting
tags:
- PDF
- FreeTool
- DocumentSigning
- Multilingual
- Privacy
---
