---
acting_count: 89
action_class_counts:
  acting: 89
  connected: 51
api_specs:
- filename: vealth-net-health-api-openapi.yml
  format: yaml
  label: Vealth Health API
  slug: vealth-net-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-health-api-openapi.yml
- filename: vealth-net-labor-api-openapi.yml
  format: yaml
  label: Vealth Labor API
  slug: vealth-net-labor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-labor-api-openapi.yml
- filename: vealth-net-lbc-api-openapi.yml
  format: yaml
  label: Vealth Lbc API
  slug: vealth-net-lbc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-lbc-api-openapi.yml
- filename: vealth-net-michelin-api-openapi.yml
  format: yaml
  label: Vealth Michelin API
  slug: vealth-net-michelin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-michelin-api-openapi.yml
- filename: vealth-net-retire-api-openapi.yml
  format: yaml
  label: Vealth Retire API
  slug: vealth-net-retire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-retire-api-openapi.yml
- filename: vealth-net-sdg-api-openapi.yml
  format: yaml
  label: Vealth Sdg API
  slug: vealth-net-sdg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-sdg-api-openapi.yml
- filename: vealth-net-work-api-openapi.yml
  format: yaml
  label: Vealth Work API
  slug: vealth-net-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-work-api-openapi.yml
- filename: vealth-net-x402-api-openapi.yml
  format: yaml
  label: Vealth X402 API
  slug: vealth-net-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vealth-net/openapi/vealth-net-x402-api-openapi.yml
consequence_counts:
  physical: 28
  read: 51
  safety-critical: 6
  write: 55
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Vealth Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /.well-known/vealth/bridge-route
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /.well-known/vealth/net-subscription
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /.well-known/vealth/verify-subscription
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /certificate/place
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /labor/work/:workId/back/credit
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /labor/work/:workId/settle/credit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /.well-known/vealth/agent-readiness-verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /.well-known/vealth/health-compute
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /.well-known/vealth/packet-compile
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /.well-known/vealth/provisioning-package
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /.well-known/vealth/regen-class-momentum
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /.well-known/vealth/regen-reputation
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /.well-known/vealth/regen-retirement-builder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /.well-known/vealth/retire-attach
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /.well-known/vealth/settle-on-proof
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /.well-known/vealth/starter-pack
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /.well-known/vealth/swarm-strategy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /.well-known/vealth/x402-fix
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /.well-known/vealth/x402-readiness
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /certificate/worker/:wallet
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /labor/batch-settle
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /labor/credit/provisioned
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /labor/inventory/:definitionId/vote/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /labor/payment/record
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /labor/request/withdraw
operation_count: 140
overview: 'Vealth exposes 140 API operations that an AI agent could call, of which 89 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 51 read, 55 write, 28 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vealth
provider_slug: vealth-net
slug: vealth-net-agentic-access
source_filename: vealth-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/vealth-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 140\n  by_action_class:\n    acting: 89\n    connected: 51\n  by_consequence:\n    physical: 28\n    write: 55\n    safety-critical: 6\n    read: 51\n  human_in_the_loop_required: 6\noperations:\n- path: /vealth/api/x402/build-eco-food\n  method: post\n  operationId: post__vealth_api_x402_build-eco-food\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /vealth/api/x402/build-eco-food-retire\n  method: post\n  operationId: post__vealth_api_x402_build-eco-food-retire\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/klima2-retire\n  method: post\n  operationId: post__.well-known_vealth_klima2-retire\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vealth/api/x402/lbc/report\n  method: post\n  operationId: post__vealth_api_x402_lbc_report\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vealth/api/x402/lbc/scan\n  method: post\n  operationId: post__vealth_api_x402_lbc_scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vealth/api/x402/michelin/score\n  method: post\n  operationId: post__vealth_api_x402_michelin_score\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /vealth/api/x402/sdg/assess\n  method: post\n  operationId: post__vealth_api_x402_sdg_assess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/agent-kit\n  method: post\n  operationId: post__.well-known_vealth_agent-kit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/agent-readiness\n  method: post\n  operationId: post__.well-known_vealth_agent-readiness\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/agent-readiness-verify\n  method: post\n  operationId: post__.well-known_vealth_agent-readiness-verify\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/ai-retire-bundler\n  method: post\n  operationId: post__.well-known_vealth_ai-retire-bundler\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /.well-known/vealth/bridge-route\n  method: post\n  operationId: post__.well-known_vealth_bridge-route\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /.well-known/vealth/carbon-retired\n  method: post\n  operationId: post__.well-known_vealth_carbon-retired\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/cert-authenticate\n  method: post\n  operationId: post__.well-known_vealth_cert-authenticate\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/cross-verify\n  method: post\n  operationId: post__.well-known_vealth_cross-verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/ewp-adoption-sim\n  method: post\n  operationId: post__.well-known_vealth_ewp-adoption-sim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /.well-known/vealth/health-compute\n  method: post\n  operationId: post__.well-known_vealth_health-compute\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/health-packet\n  method: post\n  operationId: post__.well-known_vealth_health-packet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/method-template\n  method: post\n  operationId: post__.well-known_vealth_method-template\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/michelin-gap-analyzer\n  method: post\n  operationId: post__.well-known_vealth_michelin-gap-analyzer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/net-subscription\n  method: post\n  operationId: post__.well-known_vealth_net-subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /.well-known/vealth/net-subscription-plus\n  method: post\n  operationId: post__.well-known_vealth_net-subscription-plus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/nrel-solar-yield-batch\n  method: post\n  operationId: post__.well-known_vealth_nrel-solar-yield-batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/packet-compile\n  method: post\n  operationId: post__.well-known_vealth_packet-compile\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/provisioning-package\n  method: post\n  operationId: post__.well-known_vealth_provisioning-package\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/regen-class-momentum\n  method: post\n  operationId: post__.well-known_vealth_regen-class-momentum\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/regen-methodology-draft\n  method: post\n  operationId: post__.well-known_vealth_regen-methodology-draft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/regen-reputation\n  method: post\n  operationId: post__.well-known_vealth_regen-reputation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/regen-retirement-builder\n  method: post\n  operationId: post__.well-known_vealth_regen-retirement-builder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/regen-rfc-reviewer\n  method: post\n  operationId: post__.well-known_vealth_regen-rfc-reviewer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/retire-attach\n\
  \  method: post\n  operationId: post__.well-known_vealth_retire-attach\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/settle-on-proof\n  method: post\n  operationId: post__.well-known_vealth_settle-on-proof\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/settlement-attest\n  method: post\n  operationId: post__.well-known_vealth_settlement-attest\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/site-integrity-verify\n  method: post\n  operationId: post__.well-known_vealth_site-integrity-verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/site-sweep\n  method: post\n  operationId: post__.well-known_vealth_site-sweep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /.well-known/vealth/standards-classifier\n  method: post\n  operationId: post__.well-known_vealth_standards-classifier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/starter-pack\n  method: post\n  operationId: post__.well-known_vealth_starter-pack\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/sustainability-disclosure-verify\n  method: post\n  operationId: post__.well-known_vealth_sustainability-disclosure-verify\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/swarm-strategy\n  method: post\n  operationId: post__.well-known_vealth_swarm-strategy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/tco2e-oracle\n  method: post\n  operationId: post__.well-known_vealth_tco2e-oracle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/verifiable-work-match\n  method: post\n  operationId: post__.well-known_vealth_verifiable-work-match\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/verify-badge\n  method: post\n  operationId: post__.well-known_vealth_verify-badge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/verify-claim\n  method: post\n  operationId: post__.well-known_vealth_verify-claim\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/verify-subscription\n  method: post\n  operationId: post__.well-known_vealth_verify-subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /.well-known/vealth/wallet-reputation\n  method: post\n  operationId: post__.well-known_vealth_wallet-reputation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/work-near\n  method: post\n  operationId: post__.well-known_vealth_work-near\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/work-packet\n  method: post\n  operationId: post__.well-known_vealth_work-packet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/work-proof-check\n  method: post\n  operationId: post__.well-known_vealth_work-proof-check\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/work-tco2e\n  method: post\n  operationId: post__.well-known_vealth_work-tco2e\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/x402-fix\n  method: post\n  operationId: post__.well-known_vealth_x402-fix\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/vealth/x402-readiness\n  method: post\n  operationId: post__.well-known_vealth_x402-readiness\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /certificate/place\n  method: post\n  operationId: post__certificate_place\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /certificate/worker/:wallet\n  method: post\n  operationId:\
  \ post__certificate_worker_:wallet\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify/dca-guard-card/issue\n  method: post\n  operationId: post__verify_dca-guard-card_issue\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /labor\n  method: get\n  operationId: get__labor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /labor/stats\n  method: get\n  operationId: get__labor_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/stats/summary\n  method: get\n  operationId: get__labor_stats_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/stats/board\n  method: get\n  operationId: get__labor_stats_board\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/projections/zzz\n  method: get\n  operationId: get__labor_projections_zzz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/settled\n  method: get\n  operationId: get__labor_settled\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/accountability\n  method: get\n  operationId: get__labor_accountability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/work/:workId/accountability\n  method: get\n  operationId: get__labor_work__workId_accountability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/place/resolve\n  method: get\n  operationId: get__labor_place_resolve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/place/:ref\n  method: get\n  operationId: get__labor_place__ref\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/standing\n  method: get\n  operationId: get__labor_standing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/votes/tally\n  method: get\n  operationId: get__labor_votes_tally\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/work/:workId/votes\n  method: get\n  operationId: get__labor_work__workId_votes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/work/:workId/backers\n  method: get\n  operationId: get__labor_work__workId_backers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /labor/work/:workId/token-terms\n  method: get\n  operationId: get__labor_work__workId_token-terms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/work/:workId/credit-terms\n  method: get\n  operationId: get__labor_work__workId_credit-terms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/inventory\n  method: get\n  operationId: get__labor_inventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/inventory/votes/tally\n  method: get\n  operationId: get__labor_inventory_votes_tally\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/posted-definition-ids\n\
  \  method: get\n  operationId: get__labor_posted-definition-ids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/titles\n  method: get\n  operationId: get__labor_titles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/worker/:wallet/record\n  method: get\n  operationId: get__labor_worker__wallet_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/worker/:wallet/titles\n  method: get\n  operationId: get__labor_worker__wallet_titles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/worker/:wallet/compare\n  method: get\n  operationId: get__labor_worker__wallet_compare\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/worker/:wallet/attestations\n  method: get\n  operationId: get__labor_worker__wallet_attestations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/worker/:wallet/attestations\n  method: post\n  operationId: post__labor_worker__wallet_attestations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /labor/problems\n  method: get\n  operationId: get__labor_problems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /labor/funding\n  method: get\n  operationId: get__labor_funding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/fundable-jobs.json\n  method: get\n  operationId: get__labor_fundable-jobs.json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/work/search\n  method: get\n  operationId: get__labor_work_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/work/first\n  method: get\n  operationId: get__labor_work_first\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/work/advanced-search\n  method: get\n  operationId:\
  \ get__labor_work_advanced-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/work/:workId\n  method: get\n  operationId: get__labor_work__workId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/starter-package\n  method: get\n  operationId: get__labor_starter-package\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/work/:workId/economics\n  method: get\n  operationId: get__labor_work__workId_economics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/work/:workId/tile.svg\n  method: get\n  operationId: get__labor_work__workId_tile.svg\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/work/:workId/card.svg\n  method: get\n  operationId: get__labor_work__workId_card.svg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/work/:workId/bids\n  method: get\n  operationId: get__labor_work__workId_bids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/reputation/:wallet\n  method: get\n  operationId: get__labor_reputation__wallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/credit/:wallet\n  method: get\n  operationId: get__labor_credit__wallet\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/unison\n  method: get\n  operationId: get__labor_unison\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/requests\n  method: get\n  operationId: get__labor_requests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/workers/search\n  method: get\n  operationId: get__labor_workers_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/worker/:wallet/portfolio\n  method: get\n  operationId: get__labor_worker__wallet_portfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /labor/creator/:wallet/posted\n  method: get\n  operationId: get__labor_creator__wallet_posted\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/funder/:wallet/funded\n  method: get\n  operationId: get__labor_funder__wallet_funded\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /labor/skill-match/:wallet\n  method: get\n  operationId: get__labor_skill-match__wallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (45 KB total) ---\n# Full source: https://artifacts.apis.io/vealth-net/agentic-access/vealth-net-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/vealth-net/agentic-access/vealth-net-agentic-access.yml
summary_line: 140 operations · 89 acting · 6 human-in-the-loop
tags:
- Company
- Ecological
- Platform
- Coordination
- Sustainable
---
