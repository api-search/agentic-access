---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 19
api_specs:
- filename: pickshade-com-audit-palette-api-openapi.yml
  format: yaml
  label: PickShade Audit Palette API
  slug: pickshade-com-audit-palette-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-audit-palette-api-openapi.yml
- filename: pickshade-com-build-system-api-openapi.yml
  format: yaml
  label: PickShade Build System API
  slug: pickshade-com-build-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-build-system-api-openapi.yml
- filename: pickshade-com-check-contrast-api-openapi.yml
  format: yaml
  label: PickShade Check Contrast API
  slug: pickshade-com-check-contrast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-check-contrast-api-openapi.yml
- filename: pickshade-com-check-gamut-api-openapi.yml
  format: yaml
  label: PickShade Check Gamut API
  slug: pickshade-com-check-gamut-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-check-gamut-api-openapi.yml
- filename: pickshade-com-compare-colors-api-openapi.yml
  format: yaml
  label: PickShade Compare Colors API
  slug: pickshade-com-compare-colors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-compare-colors-api-openapi.yml
- filename: pickshade-com-convert-color-api-openapi.yml
  format: yaml
  label: PickShade Convert Color API
  slug: pickshade-com-convert-color-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-convert-color-api-openapi.yml
- filename: pickshade-com-export-tokens-api-openapi.yml
  format: yaml
  label: PickShade Export Tokens API
  slug: pickshade-com-export-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-export-tokens-api-openapi.yml
- filename: pickshade-com-find-colors-api-openapi.yml
  format: yaml
  label: PickShade Find Colors API
  slug: pickshade-com-find-colors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-find-colors-api-openapi.yml
- filename: pickshade-com-fix-contrast-api-openapi.yml
  format: yaml
  label: PickShade Fix Contrast API
  slug: pickshade-com-fix-contrast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-fix-contrast-api-openapi.yml
- filename: pickshade-com-generate-palette-api-openapi.yml
  format: yaml
  label: PickShade Generate Palette API
  slug: pickshade-com-generate-palette-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-generate-palette-api-openapi.yml
- filename: pickshade-com-generate-scale-api-openapi.yml
  format: yaml
  label: PickShade Generate Scale API
  slug: pickshade-com-generate-scale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-generate-scale-api-openapi.yml
- filename: pickshade-com-harmonies-api-openapi.yml
  format: yaml
  label: PickShade Harmonies API
  slug: pickshade-com-harmonies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-harmonies-api-openapi.yml
- filename: pickshade-com-make-gradient-api-openapi.yml
  format: yaml
  label: PickShade Make Gradient API
  slug: pickshade-com-make-gradient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-make-gradient-api-openapi.yml
- filename: pickshade-com-mix-colors-api-openapi.yml
  format: yaml
  label: PickShade Mix Colors API
  slug: pickshade-com-mix-colors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-mix-colors-api-openapi.yml
- filename: pickshade-com-nearest-names-api-openapi.yml
  format: yaml
  label: PickShade Nearest Names API
  slug: pickshade-com-nearest-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-nearest-names-api-openapi.yml
- filename: pickshade-com-parse-color-api-openapi.yml
  format: yaml
  label: PickShade Parse Color API
  slug: pickshade-com-parse-color-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-parse-color-api-openapi.yml
- filename: pickshade-com-simulate-cvd-api-openapi.yml
  format: yaml
  label: PickShade Simulate Cvd API
  slug: pickshade-com-simulate-cvd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-simulate-cvd-api-openapi.yml
- filename: pickshade-com-tints-shades-api-openapi.yml
  format: yaml
  label: PickShade Tints Shades API
  slug: pickshade-com-tints-shades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickshade-com/openapi/pickshade-com-tints-shades-api-openapi.yml
consequence_counts:
  read: 19
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PickShade Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 35
overview: 'PickShade exposes 35 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PickShade
provider_slug: pickshade-com
slug: pickshade-com-agentic-access
source_filename: pickshade-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/pickshade-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 19\n    acting: 16\n  by_consequence:\n    read: 19\n    write: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/parse-color\n  method: get\n  operationId: parse_color_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/parse-color\n  method: post\n  operationId: parse_color\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/convert-color\n  method: get\n  operationId: convert_color_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/convert-color\n  method: post\n  operationId: convert_color\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/find-colors\n  method: get\n  operationId: find_colors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/find-colors\n  method: post\n  operationId: find_colors\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/check-contrast\n  method: get\n  operationId: check_contrast_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/check-contrast\n  method: post\n  operationId: check_contrast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/fix-contrast\n  method: get\n  operationId: fix_contrast_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fix-contrast\n  method: post\n  operationId: fix_contrast\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/audit-palette\n  method: get\n  operationId: audit_palette_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/audit-palette\n  method: post\n  operationId: audit_palette\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/check-gamut\n  method: get\n  operationId: check_gamut_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/check-gamut\n  method: post\n  operationId: check_gamut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/nearest-names\n  method: get\n  operationId: nearest_names_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nearest-names\n  method: post\n  operationId: nearest_names\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare-colors\n  method: get\n  operationId: compare_colors_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare-colors\n  method: post\n  operationId: compare_colors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/generate-scale\n  method: get\n  operationId: generate_scale_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/generate-scale\n  method: post\n  operationId: generate_scale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/tints-shades\n  method: get\n  operationId: tints_shades_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tints-shades\n  method: post\n  operationId: tints_shades\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/harmonies\n  method: get\n  operationId: harmonies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/harmonies\n  method: post\n  operationId: harmonies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mix-colors\n  method: get\n  operationId: mix_colors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mix-colors\n  method: post\n  operationId: mix_colors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/make-gradient\n  method: get\n  operationId: make_gradient_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/make-gradient\n\
  \  method: post\n  operationId: make_gradient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/generate-palette\n  method: get\n  operationId: generate_palette_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/generate-palette\n  method: post\n  operationId: generate_palette\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/simulate-cvd\n  method: get\n  operationId: simulate_cvd_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/simulate-cvd\n  method: post\n  operationId: simulate_cvd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/export-tokens\n  method: post\n  operationId: export_tokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/build-system\n  method: get\n  operationId: build_system_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/build-system\n  method: post\n  operationId: build_system\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pickshade-com/agentic-access/pickshade-com-agentic-access.yml
summary_line: 35 operations · 16 acting
tags:
- Color Picker
- Tailwind CSS
- Designer Tools
- Developer Tools
---
