---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 51
api_specs:
- filename: pkgseek-com-agent-api-openapi.yml
  format: yaml
  label: PkgSeek Agent API
  slug: pkgseek-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-agent-api-openapi.yml
- filename: pkgseek-com-elf-api-openapi.yml
  format: yaml
  label: PkgSeek Elf API
  slug: pkgseek-com-elf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-elf-api-openapi.yml
- filename: pkgseek-com-files-api-openapi.yml
  format: yaml
  label: PkgSeek Files API
  slug: pkgseek-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-files-api-openapi.yml
- filename: pkgseek-com-install-api-openapi.yml
  format: yaml
  label: PkgSeek Install API
  slug: pkgseek-com-install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-install-api-openapi.yml
- filename: pkgseek-com-management-api-openapi.yml
  format: yaml
  label: PkgSeek Management API
  slug: pkgseek-com-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-management-api-openapi.yml
- filename: pkgseek-com-meta-api-openapi.yml
  format: yaml
  label: PkgSeek Meta API
  slug: pkgseek-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-meta-api-openapi.yml
- filename: pkgseek-com-migration-api-openapi.yml
  format: yaml
  label: PkgSeek Migration API
  slug: pkgseek-com-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-migration-api-openapi.yml
- filename: pkgseek-com-openwrt-api-openapi.yml
  format: yaml
  label: PkgSeek Openwrt API
  slug: pkgseek-com-openwrt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-openwrt-api-openapi.yml
- filename: pkgseek-com-packages-api-openapi.yml
  format: yaml
  label: PkgSeek Packages API
  slug: pkgseek-com-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-packages-api-openapi.yml
- filename: pkgseek-com-reports-api-openapi.yml
  format: yaml
  label: PkgSeek Reports API
  slug: pkgseek-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-reports-api-openapi.yml
- filename: pkgseek-com-search-api-openapi.yml
  format: yaml
  label: PkgSeek Search API
  slug: pkgseek-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-search-api-openapi.yml
- filename: pkgseek-com-security-api-openapi.yml
  format: yaml
  label: PkgSeek Security API
  slug: pkgseek-com-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-security-api-openapi.yml
- filename: pkgseek-com-tools-api-openapi.yml
  format: yaml
  label: PkgSeek Tools API
  slug: pkgseek-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-tools-api-openapi.yml
consequence_counts:
  read: 51
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PkgSeek Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 65
overview: 'PkgSeek exposes 65 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 51 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PkgSeek
provider_slug: pkgseek-com
slug: pkgseek-com-agentic-access
source_filename: pkgseek-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pkgseek-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 65\n  by_action_class:\n    connected: 51\n    acting: 14\n  by_consequence:\n    read: 51\n    write: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  operationId: readiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent\n  method: get\n  operationId: agent_manifest\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/context\n  method: get\n  operationId: agent_context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/alerts\n  method: get\n  operationId: alert_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audit\n  method: post\n  operationId: run_audit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/catalog/coordinates\n  method: get\n  operationId: catalog_coordinates\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes/packages\n  method: get\n  operationId: recent_package_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cnnvd\n  method: get\n  operationId: cnnvd_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cnnvd/{id}\n  method: get\n  operationId: cnnvd_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/commands\n  method: get\n  operationId: command_recipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/compare\n  method: get\n  operationId: compare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compare/batch\n  method: get\n  operationId: capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compare/batch\n  method: post\n  operationId: compare_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/corrections\n  method: post\n  operationId: submit_correction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cves\n  method: get\n  operationId: cve_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cves/{id}\n  method: get\n  operationId: cve_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/doctor\n  method: post\n  operationId: doctor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/elf/analyze\n  method: post\n  operationId: elf_analyze\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files\n  method: get\n  operationId: file_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/guides\n  method: get\n  operationId: guides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/identify\n  method: get\n  operationId: knowledge_identify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/index-health\n  method: get\n  operationId: index_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/install\n  method: get\n  operationId: install_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lifecycle/check\n  method: post\n  operationId: lifecycle_policy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lifecycle/distros/{distro}\n  method: get\n  operationId: lifecycle_distro\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lifecycle/health\n  method: get\n  operationId: lifecycle_health\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lifecycle/products/{product}\n  method: get\n  operationId: lifecycle_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/migrate\n  method: post\n  operationId: migrate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/openwrt/search\n  method: get\n  operationId: openwrt_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/packages/{distro}/{name}\n  method: get\n  operationId: detail\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/packages/{distro}/{name}/availability\n  method: get\n  operationId: availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/packages/{distro}/{name}/files\n  method: get\n  operationId: package_files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/packages/{distro}/{name}/graph\n  method: get\n  operationId: dep_graph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/packages/{distro}/{name}/history\n  method: get\n  operationId: history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /v1/packages/{name}/relations\n  method: get\n  operationId: package_relations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports\n  method: post\n  operationId: create_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reports/{id}\n  method: get\n  operationId: get_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{id}/comments\n  method: get\n  operationId: get_report_comments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{id}/comments\n  method: post\n  operationId: add_report_comment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reports/{id}/export\n  method: get\n  operationId: report_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{id}/findings\n  method: get\n  operationId: report_findings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{id}/items\n  method: get\n  operationId: report_items\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sitemap\n  method: get\n  operationId: sitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sitemap/cnnvd\n  method: get\n  operationId: cnnvd_sitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sitemap/cnnvd/count\n  method: get\n  operationId: cnnvd_sitemap_count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sitemap/count\n  method: get\n  operationId:\
  \ sitemap_count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sitemap/names\n  method: get\n  operationId: sitemap_names\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sitemap/names/count\n  method: get\n  operationId: sitemap_name_count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snapshots\n  method: get\n  operationId: package_snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools\n  method: get\n  operationId: knowledge_tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/tools/drift\n  method: get\n  operationId: knowledge_drift\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/install-script\n  method: post\n  operationId: install_script\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/resolve\n  method: get\n  operationId: knowledge_resolve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/{id}\n  method: get\n  operationId: knowledge_tool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trends\n  method: get\n  operationId: public_trends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/upgrade-policy\n  method: post\n  operationId: upgrade_policy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/upgrade-report\n  method: get\n  operationId: upgrade_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/upgrade-report/export\n  method: get\n  operationId: upgrade_report_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watch\n  method: post\n  operationId: run_watch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watch/capabilities\n  method: get\n  operationId: watch_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watch/{id}\n  method: get\n  operationId: watch_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watch/{id}\n  method: delete\n  operationId: delete_watch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watch/{id}\n  method: patch\n  operationId: update_watch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pkgseek-com/agentic-access/pkgseek-com-agentic-access.yml
summary_line: 65 operations · 14 acting
tags:
- Package
- Search
- Open Source
- Linux
- DevOps
---
