---
acting_count: 0
action_class_counts:
  connected: 31
api_specs:
- filename: f-keys-com-measurement-tables-api-openapi.yml
  format: yaml
  label: F-Keys Creative LLC Measurement tables API
  slug: f-keys-com-measurement-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/f-keys-com/openapi/f-keys-com-measurement-tables-api-openapi.yml
- filename: f-keys-com-status-api-openapi.yml
  format: yaml
  label: F-Keys Creative LLC Status API
  slug: f-keys-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/f-keys-com/openapi/f-keys-com-status-api-openapi.yml
consequence_counts:
  read: 31
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: F-Keys Creative LLC Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 31
overview: 'F-Keys Creative LLC exposes 31 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: F-Keys Creative LLC
provider_slug: f-keys-com
slug: f-keys-com-agentic-access
source_filename: f-keys-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/f-keys-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 31\n  by_consequence:\n    read: 31\n  human_in_the_loop_required: 0\noperations:\n- path: /gonzalgo/choice-strength/choice-strength.json\n  method: get\n  operationId: gonzalgo_choice_strength_choice_strength\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/cleanable/cleanable.json\n  method: get\n  operationId: gonzalgo_cleanable_cleanable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /gonzalgo/controlled-tactics/controlled-tactics.json\n  method: get\n  operationId: gonzalgo_controlled_tactics_controlled_tactics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/dominator-table/dominator-table.json\n  method: get\n  operationId: gonzalgo_dominator_table_dominator_table\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/entry-points/entry-points.json\n  method: get\n  operationId: gonzalgo_entry_points_entry_points\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/generated-proofs/generated-proofs.json\n  method: get\n  operationId: gonzalgo_generated_proofs_generated_proofs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-index/kernel-index.json\n  method: get\n  operationId: gonzalgo_kernel_index_kernel_index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/kernel-trust-0.1.schema.json\n  method: get\n  operationId: gonzalgo_kernel_trust_kernel_trust_0.1.schema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/aesop.json\n  method: get\n  operationId: gonzalgo_kernel_trust_profiles_aesop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/batteries.json\n  method:\
  \ get\n  operationId: gonzalgo_kernel_trust_profiles_batteries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/hol.mm.json\n  method: get\n  operationId: gonzalgo_kernel_trust_profiles_hol.mm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/iset.mm.json\n  method: get\n  operationId: gonzalgo_kernel_trust_profiles_iset.mm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/lean-core-init.json\n  method: get\n  operationId: gonzalgo_kernel_trust_profiles_lean_core_init\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/lean-core-lean.json\n  method: get\n  operationId: gonzalgo_kernel_trust_profiles_lean_core_lean\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/mathlib.json\n  method: get\n  operationId: gonzalgo_kernel_trust_profiles_mathlib\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/nf.mm.json\n  method: get\n  operationId: gonzalgo_kernel_trust_profiles_nf.mm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/plausible.json\n  method: get\n  operationId: gonzalgo_kernel_trust_profiles_plausible\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/proofwidgets.json\n  method: get\n  operationId: gonzalgo_kernel_trust_profiles_proofwidgets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/ql.mm.json\n  method: get\n  operationId: gonzalgo_kernel_trust_profiles_ql.mm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/qq.json\n  method: get\n  operationId: gonzalgo_kernel_trust_profiles_qq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/set.mm.json\n  method: get\n\
  \  operationId: gonzalgo_kernel_trust_profiles_set.mm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/kernel-trust/profiles/std.json\n  method: get\n  operationId: gonzalgo_kernel_trust_profiles_std\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/metamath-axioms/metamath-axioms.json\n  method: get\n  operationId: gonzalgo_metamath_axioms_metamath_axioms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/module-spend/module-spend.json\n  method: get\n  operationId: gonzalgo_module_spend_module_spend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /gonzalgo/setmm-axioms/setmm-axioms.json\n  method: get\n  operationId: gonzalgo_setmm_axioms_setmm_axioms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/site-diagnosis/site-diagnosis.json\n  method: get\n  operationId: gonzalgo_site_diagnosis_site_diagnosis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/spend-points/spend-points.json\n  method: get\n  operationId: gonzalgo_spend_points_spend_points\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/substitution-ledger/substitution-ledger.json\n  method: get\n  operationId: gonzalgo_substitution_ledger_substitution_ledger\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/tactic-bands/tactic-bands.json\n  method: get\n  operationId: gonzalgo_tactic_bands_tactic_bands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gonzalgo/version-delta/version-delta.json\n  method: get\n  operationId: gonzalgo_version_delta_version_delta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/latest.json\n  method: get\n  operationId: status_latest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/f-keys-com/agentic-access/f-keys-com-agentic-access.yml
summary_line: 31 operations
tags:
- Software Studio
- Web Development
- Verification Tools
- Florida
- Small Business
---
