---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 28
api_specs:
- filename: brewpage-files-api-openapi.yml
  format: yaml
  label: BrewPage Files API
  slug: brewpage-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-files-api-openapi.yml
- filename: brewpage-gallery-api-openapi.yml
  format: yaml
  label: BrewPage Gallery API
  slug: brewpage-gallery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-gallery-api-openapi.yml
- filename: brewpage-html-api-openapi.yml
  format: yaml
  label: BrewPage HTML API
  slug: brewpage-html-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-html-api-openapi.yml
- filename: brewpage-json-api-openapi.yml
  format: yaml
  label: BrewPage JSON API
  slug: brewpage-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-json-api-openapi.yml
- filename: brewpage-kv-api-openapi.yml
  format: yaml
  label: BrewPage KV API
  slug: brewpage-kv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-kv-api-openapi.yml
- filename: brewpage-namespace-api-openapi.yml
  format: yaml
  label: BrewPage Namespace API
  slug: brewpage-namespace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-namespace-api-openapi.yml
- filename: brewpage-owner-check-api-openapi.yml
  format: yaml
  label: BrewPage Owner Check API
  slug: brewpage-owner-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-owner-check-api-openapi.yml
- filename: brewpage-preview-api-openapi.yml
  format: yaml
  label: BrewPage Preview API
  slug: brewpage-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-preview-api-openapi.yml
- filename: brewpage-reports-api-openapi.yml
  format: yaml
  label: BrewPage Reports API
  slug: brewpage-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-reports-api-openapi.yml
- filename: brewpage-seo-api-openapi.yml
  format: yaml
  label: BrewPage SEO API
  slug: brewpage-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-seo-api-openapi.yml
- filename: brewpage-short-links-api-openapi.yml
  format: yaml
  label: BrewPage Short Links API
  slug: brewpage-short-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-short-links-api-openapi.yml
- filename: brewpage-sites-api-openapi.yml
  format: yaml
  label: BrewPage Sites API
  slug: brewpage-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-sites-api-openapi.yml
- filename: brewpage-stats-api-openapi.yml
  format: yaml
  label: BrewPage Stats API
  slug: brewpage-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-stats-api-openapi.yml
- filename: brewpage-hosting-management-api-openapi.yml
  format: yaml
  label: BrewPage Hosting Management API
  slug: brewpage-hosting-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-hosting-management-api-openapi.yml
- filename: brewpage-owner-token-api-openapi.yml
  format: yaml
  label: BrewPage Owner Token API
  slug: brewpage-owner-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brewpage/openapi/brewpage-owner-token-api-openapi.yml
consequence_counts:
  read: 28
  safety-critical: 1
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: BrewPage Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/{type}/{ns}/{id}/access/revoke
operation_count: 46
overview: 'BrewPage exposes 46 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read, 17 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BrewPage
provider_slug: brewpage
slug: brewpage-agentic-access
source_filename: brewpage-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/brewpage-files-api-openapi.yml, openapi/brewpage-gallery-api-openapi.yml, openapi/brewpage-hosting-management-api-openapi.yml,\n  openapi/brewpage-html-api-openapi.yml, openapi/brewpage-json-api-openapi.yml, openapi/brewpage-kv-api-openapi.yml,\n  openapi/brewpage-namespace-api-openapi.yml, openapi/brewpage-owner-check-api-openapi.yml,\n  openapi/brewpage-owner-token-api-openapi.yml, openapi/brewpage-preview-api-openapi.yml, openapi/brewpage-reports-api-openapi.yml,\n  openapi/brewpage-seo-api-openapi.yml, openapi/brewpage-short-links-api-openapi.yml, openapi/brewpage-sites-api-openapi.yml,\n  openapi/brewpage-stats-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n\
  \  by_action_class:\n    connected: 28\n    acting: 18\n  by_consequence:\n    read: 28\n    write: 17\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/files\n  method: get\n  operationId: list_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/files\n  method: post\n  operationId: upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/files/{ns}/{id}\n  method: get\n  operationId: download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/files/{ns}/{id}\n  method: delete\n  operationId: delete_2\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gallery\n  method: get\n  operationId: getGallery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{type}/{ns}/{id}/access/revoke\n  method: post\n  operationId: revokeReaderAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/{type}/{ns}/{id}/hosting\n  method: get\n  operationId: getHosting\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{type}/{ns}/{id}/hosting\n  method: patch\n  operationId: updateHosting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/html/{ns}/{id}\n  method: get\n  operationId: getById_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/html/{ns}/{id}\n  method: put\n  operationId: update_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/html/{ns}/{id}\n  method: delete\n  operationId: delete_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/html\n  method: post\n  operationId: create_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/html/{ns}/{id}/source\n  method: get\n  operationId: getHtmlSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/html/{ns}/{id}/settings\n\
  \  method: get\n  operationId: getHtmlSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/json/{ns}/{id}\n  method: get\n  operationId: getById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/json/{ns}/{id}\n  method: put\n  operationId: update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/json/{ns}/{id}\n  method: delete\n  operationId: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/json\n  method: get\n  operationId: list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/json\n  method: post\n  operationId: create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/kv/{ns}/{id}/{key}\n  method: get\n  operationId: getKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/kv/{ns}/{id}/{key}\n  method: put\n  operationId: upsertKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/kv/{ns}/{id}/{key}\n  method: delete\n  operationId: deleteKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/kv\n  method: get\n  operationId: listStores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/kv\n  method: post\n  operationId: createStore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/kv/{ns}/{id}\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/kv/{ns}/{id}\n  method: delete\n  operationId: deleteKvStore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/namespace/random\n  method: get\n  operationId: randomNamespace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/{ns}/{id}/owner-check\n  method: get\n  operationId: ownerCheck\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/owner-token\n  method: get\n  operationId: generateOwnerToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview/{ns}/{id}.png\n  method: get\n  operationId: preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview/{ns}/{id}.jpg\n  method: get\n  operationId: previewJpeg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview-html/{ns}/{id}\n  method: get\n  operationId: previewHtml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports\n\
  \  method: post\n  operationId: submitReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{key}.txt\n  method: get\n  operationId: serveKeyFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /galleries\n  method: get\n  operationId: galleries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sitemap.xml\n  method: get\n  operationId: sitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sitemap-index.xml\n  method: get\n \
  \ operationId: sitemapIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sitemap-images.xml\n  method: get\n  operationId: sitemapImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{ns}/{id}\n  method: get\n  operationId: resolve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{ns}/{id}/{sub}\n  method: get\n  operationId: resolveWithSub\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sites/{ns}/{id}\n  method: get\n  operationId: getSiteInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/sites/{ns}/{id}\n  method: put\n  operationId: republishSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sites/{ns}/{id}\n  method: delete\n  operationId: deleteSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sites\n  method: post\n  operationId: uploadSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sites/{ns}/{id}/files/{filePath}\n  method: get\n  operationId: serveSiteFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/brewpage/agentic-access/brewpage-agentic-access.yml
summary_line: 46 operations · 18 acting · 1 human-in-the-loop
tags:
- Hosting
- Markdown
- HTML
- AI Artifacts
- File Hosting
- Developer Tools
---
