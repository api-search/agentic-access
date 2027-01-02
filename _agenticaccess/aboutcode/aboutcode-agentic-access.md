---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 16
api_specs:
- filename: aboutcode-advisories-api-openapi.yml
  format: yaml
  label: AboutCode Advisories API
  slug: aboutcode-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-advisories-api-openapi.yml
- filename: aboutcode-affected-by-advisories-api-openapi.yml
  format: yaml
  label: AboutCode Affected By Advisories API
  slug: aboutcode-affected-by-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-affected-by-advisories-api-openapi.yml
- filename: aboutcode-fixing-advisories-api-openapi.yml
  format: yaml
  label: AboutCode Fixing Advisories API
  slug: aboutcode-fixing-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-fixing-advisories-api-openapi.yml
- filename: aboutcode-from-purl-api-openapi.yml
  format: yaml
  label: AboutCode From Purl API
  slug: aboutcode-from-purl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-from-purl-api-openapi.yml
- filename: aboutcode-package-types-api-openapi.yml
  format: yaml
  label: AboutCode Package Types API
  slug: aboutcode-package-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-package-types-api-openapi.yml
- filename: aboutcode-resources-api-openapi.yml
  format: yaml
  label: AboutCode Resources API
  slug: aboutcode-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-resources-api-openapi.yml
- filename: aboutcode-to-purl-api-openapi.yml
  format: yaml
  label: AboutCode To Purl API
  slug: aboutcode-to-purl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-to-purl-api-openapi.yml
- filename: aboutcode-users-api-openapi.yml
  format: yaml
  label: AboutCode Users API
  slug: aboutcode-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-users-api-openapi.yml
- filename: aboutcode-validate-api-openapi.yml
  format: yaml
  label: AboutCode Validate API
  slug: aboutcode-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-validate-api-openapi.yml
- filename: aboutcode-packages-api-openapi.yml
  format: yaml
  label: AboutCode Packages API
  slug: aboutcode-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-packages-api-openapi.yml
consequence_counts:
  read: 16
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AboutCode Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'AboutCode exposes 21 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AboutCode
provider_slug: aboutcode
slug: aboutcode-agentic-access
source_filename: aboutcode-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/aboutcode-purldb-openapi.yml, openapi/aboutcode-vulnerablecode-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 16\n    acting: 5\n  by_consequence:\n    read: 16\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/from_purl/purl2git/\n  method: get\n  operationId: from_purl_purl2git_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packages/\n  method: get\n  operationId: packages_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/packages/{uuid}/\n  method: get\n  operationId: packages_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packages/{uuid}/get_enhanced_package_data/\n  method: get\n  operationId: packages_get_enhanced_package_data_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packages/{uuid}/history/\n  method: get\n  operationId: packages_history_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packages/{uuid}/latest_version/\n  method: get\n  operationId: packages_latest_version_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/packages/{uuid}/reindex_package/\n  method: get\n  operationId: packages_reindex_package_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packages/{uuid}/resources/\n  method: get\n  operationId: packages_resources_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packages/{uuid}/sbom/\n  method: get\n  operationId: packages_sbom_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packages/filter_by_checksums/\n  method: post\n  operationId: packages_filter_by_checksums_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/resources/\n  method: get\n  operationId: resources_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/resources/{sha1}/\n  method: get\n  operationId: resources_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/resources/filter_by_checksums/\n  method: post\n  operationId: resources_filter_by_checksums_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/to_purl/go/\n  method: get\n  operationId: to_purl_go_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/users/@purldb/inbox\n  method: post\n  operationId: users_@purldb_inbox_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/validate/\n  method: get\n  operationId: validate_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/packages/\n  method: post\n  operationId: v3_packages_retrieve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/advisories/\n  method: post\n  operationId: v3_advisories_retrieve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/affected-by-advisories/\n  method: get\n  operationId: v3_affected_by_advisories_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/fixing-advisories/\n  method: get\n  operationId: v3_fixing_advisories_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v3/package-types/\n  method: get\n  operationId: v3_package_types_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/aboutcode/agentic-access/aboutcode-agentic-access.yml
summary_line: 21 operations · 5 acting
tags:
- Open Source
- Software Composition Analysis
- Vulnerabilities
- Licenses
- Package URL
- SBOM
- Security
---
