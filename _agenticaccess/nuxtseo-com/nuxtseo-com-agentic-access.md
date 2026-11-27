---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 49
api_specs:
- filename: nuxtseo-com-account-api-openapi.yml
  format: yaml
  label: Nuxt SEO Account API
  slug: nuxtseo-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuxtseo-com/openapi/nuxtseo-com-account-api-openapi.yml
- filename: nuxtseo-com-actions-api-openapi.yml
  format: yaml
  label: Nuxt SEO Actions API
  slug: nuxtseo-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuxtseo-com/openapi/nuxtseo-com-actions-api-openapi.yml
- filename: nuxtseo-com-audit-api-openapi.yml
  format: yaml
  label: Nuxt SEO Audit API
  slug: nuxtseo-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuxtseo-com/openapi/nuxtseo-com-audit-api-openapi.yml
- filename: nuxtseo-com-indexing-api-openapi.yml
  format: yaml
  label: Nuxt SEO Indexing API
  slug: nuxtseo-com-indexing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuxtseo-com/openapi/nuxtseo-com-indexing-api-openapi.yml
- filename: nuxtseo-com-pages-api-openapi.yml
  format: yaml
  label: Nuxt SEO Pages API
  slug: nuxtseo-com-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuxtseo-com/openapi/nuxtseo-com-pages-api-openapi.yml
- filename: nuxtseo-com-research-api-openapi.yml
  format: yaml
  label: Nuxt SEO Research API
  slug: nuxtseo-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuxtseo-com/openapi/nuxtseo-com-research-api-openapi.yml
- filename: nuxtseo-com-search-api-openapi.yml
  format: yaml
  label: Nuxt SEO Search API
  slug: nuxtseo-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuxtseo-com/openapi/nuxtseo-com-search-api-openapi.yml
- filename: nuxtseo-com-search-console-api-openapi.yml
  format: yaml
  label: Nuxt SEO Search Console API
  slug: nuxtseo-com-search-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuxtseo-com/openapi/nuxtseo-com-search-console-api-openapi.yml
- filename: nuxtseo-com-sitemaps-api-openapi.yml
  format: yaml
  label: Nuxt SEO Sitemaps API
  slug: nuxtseo-com-sitemaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuxtseo-com/openapi/nuxtseo-com-sitemaps-api-openapi.yml
- filename: nuxtseo-com-sites-api-openapi.yml
  format: yaml
  label: Nuxt SEO Sites API
  slug: nuxtseo-com-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuxtseo-com/openapi/nuxtseo-com-sites-api-openapi.yml
- filename: nuxtseo-com-timeline-api-openapi.yml
  format: yaml
  label: Nuxt SEO Timeline API
  slug: nuxtseo-com-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuxtseo-com/openapi/nuxtseo-com-timeline-api-openapi.yml
- filename: nuxtseo-com-web-analytics-api-openapi.yml
  format: yaml
  label: Nuxt SEO Web Analytics API
  slug: nuxtseo-com-web-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuxtseo-com/openapi/nuxtseo-com-web-analytics-api-openapi.yml
consequence_counts:
  read: 49
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nuxt SEO Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 61
overview: 'Nuxt SEO exposes 61 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 49 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nuxt SEO
provider_slug: nuxtseo-com
slug: nuxtseo-com-agentic-access
source_filename: nuxtseo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nuxtseo-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 61\n  by_action_class:\n    acting: 12\n    connected: 49\n  by_consequence:\n    write: 12\n    read: 49\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/account/feedback\n  method: post\n  operationId: account.feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/telemetry\n  method: post\n  operationId: account.telemetry\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/token\n  method: get\n  operationId: account.token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/usage\n  method: get\n  operationId: account.usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites\n  method: get\n  operationId: sites.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/actions\n  method: get\n  operationId: actions.list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/actions/{actionId}\n  method: get\n  operationId: actions.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/actions/{actionId}/dismiss\n  method: post\n  operationId: actions.dismiss\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{siteId}/actions/{actionId}/resolve\n  method: post\n  operationId: actions.resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{siteId}/analytics/{view}\n  method: get\n  operationId: analytics.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/audit/changes\n  method: get\n  operationId: audit.changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/audit/content-decay\n  method: get\n  operationId: audit.content.decay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/audit/duplicates\n  method: get\n  operationId: audit.duplicate.clusters\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/audit/link-opportunities\n  method: get\n  operationId: audit.link.opportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/audit/link-structure\n  method: get\n  operationId: audit.link.structure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/backlinks/anchors\n  method: get\n  operationId: backlinks.anchors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/backlinks/history\n  method: get\n  operationId: backlinks.history\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/backlinks/recoverable\n  method: get\n  operationId: backlinks.recoverable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/backlinks/referring-domains\n  method: get\n  operationId: backlinks.referring.domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/backlinks/summary\n  method: get\n  operationId: backlinks.summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/bot-activity\n  method: get\n  operationId: analytics.bots.activity\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/mentions\n  method: get\n  operationId: mentions.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/pages/inspect\n  method: get\n  operationId: page.inspect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/pages/issues\n  method: get\n  operationId: page.issues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/pages/scan\n  method: post\n  operationId: page.scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{siteId}/performance\n  method: get\n  operationId: page.performance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/performance/pages\n  method: get\n  operationId: page.performance.pages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/performance/scans\n  method: get\n  operationId: page.performance.scans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/performance/scans/{scanId}\n  method: get\n  operationId: page.performance.scan\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/research\n  method: get\n  operationId: research.overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/research/competitors\n  method: get\n  operationId: research.competitors.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/research/competitors\n  method: post\n  operationId: research.competitors.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/sites/{siteId}/research/competitors/{competitorId}\n  method: delete\n  operationId: research.competitors.remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{siteId}/research/domain-availability\n  method: get\n  operationId: research.domain.availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/research/domain-traffic\n  method: get\n  operationId: research.domain.traffic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/research/keywords\n\
  \  method: get\n  operationId: research.keywords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/research/rankings\n  method: get\n  operationId: research.rankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/research/serp\n  method: get\n  operationId: research.serp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/search/analytics\n  method: get\n  operationId: sites.search.analytics.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/search/indexing/cohorts\n  method: get\n\
  \  operationId: sites.search.indexing.cohorts.read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/search/indexing/diagnostics\n  method: get\n  operationId: sites.search.indexing.diagnostics.read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/search/indexing/history\n  method: get\n  operationId: sites.search.indexing.history.read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/search/indexing/inspection\n  method: get\n  operationId: sites.search.indexing.inspection.read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/sites/{siteId}/search/indexing/inspection\n  method: post\n  operationId: sites.search.indexing.inspection.refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{siteId}/search/indexing/submissions\n  method: get\n  operationId: sites.search.indexing.submissions.read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/search/indexing/submissions/outcomes\n  method: get\n  operationId: sites.search.indexing.submissions.outcomes.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/sites/{siteId}/search/indexing/watches\n  method: get\n  operationId: sites.search.indexing.watches.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/search/status\n  method: get\n  operationId: sites.search.status.read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/sitemaps\n  method: get\n  operationId: sites.sitemaps.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/sitemaps/actions\n  method: post\n  operationId: sites.sitemaps.action.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{siteId}/sitemaps/inspect\n  method: get\n  operationId: sites.sitemaps.inspect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/sitemaps/submission\n  method: get\n  operationId: sites.sitemaps.submission.read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/sitemaps/urls\n  method: get\n  operationId: sites.sitemaps.urls.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/status\n  method: get\n  operationId: sites.status\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/timeline\n  method: get\n  operationId: timeline.entries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/timeline/annotations\n  method: get\n  operationId: timeline.annotations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/timeline/annotations\n  method: post\n  operationId: timeline.annotations.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{siteId}/timeline/annotations/{annotationId}\n\
  \  method: delete\n  operationId: timeline.annotations.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{siteId}/timeline/annotations/{annotationId}\n  method: patch\n  operationId: timeline.annotations.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{siteId}/vitals\n  method: get\n  operationId: page.vitals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{siteId}/vitals/findings\n\
  \  method: get\n  operationId: page.vitals.findings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nuxtseo-com/agentic-access/nuxtseo-com-agentic-access.yml
summary_line: 61 operations · 12 acting
tags:
- SEO
- Nuxt
- JavaScript
- Web Development
- Open Source
---
