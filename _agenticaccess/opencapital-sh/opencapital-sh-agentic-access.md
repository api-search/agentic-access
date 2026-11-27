---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 42
api_specs:
- filename: opencapital-sh-business-profiles-api-openapi.yml
  format: yaml
  label: OpenCapital Business profiles API
  slug: opencapital-sh-business-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencapital-sh/openapi/opencapital-sh-business-profiles-api-openapi.yml
- filename: opencapital-sh-companies-api-openapi.yml
  format: yaml
  label: OpenCapital Companies API
  slug: opencapital-sh-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencapital-sh/openapi/opencapital-sh-companies-api-openapi.yml
- filename: opencapital-sh-filings-api-openapi.yml
  format: yaml
  label: OpenCapital Filings API
  slug: opencapital-sh-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencapital-sh/openapi/opencapital-sh-filings-api-openapi.yml
- filename: opencapital-sh-metrics-and-segments-api-openapi.yml
  format: yaml
  label: OpenCapital Metrics and segments API
  slug: opencapital-sh-metrics-and-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencapital-sh/openapi/opencapital-sh-metrics-and-segments-api-openapi.yml
- filename: opencapital-sh-reported-earnings-api-openapi.yml
  format: yaml
  label: OpenCapital Reported earnings API
  slug: opencapital-sh-reported-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencapital-sh/openapi/opencapital-sh-reported-earnings-api-openapi.yml
- filename: opencapital-sh-screening-api-openapi.yml
  format: yaml
  label: OpenCapital Screening API
  slug: opencapital-sh-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencapital-sh/openapi/opencapital-sh-screening-api-openapi.yml
consequence_counts:
  read: 42
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenCapital Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 50
overview: 'OpenCapital exposes 50 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenCapital
provider_slug: opencapital-sh
slug: opencapital-sh-agentic-access
source_filename: opencapital-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/opencapital-sh-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    connected: 42\n    acting: 8\n  by_consequence:\n    read: 42\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/companies/{ticker}/metrics\n  method: get\n  operationId: listMetricsByType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/metric-sections\n  method: get\n  operationId: listMetricsBySection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/metrics/resolve-xbrl-tag\n  method: get\n  operationId: resolveXbrlTag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/segment-pages\n  method: get\n  operationId: listSegmentPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/{metricId}\n  method: get\n  operationId: getMetricDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/{metricId}/similar\n  method: get\n  operationId: listSimilarMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/metrics/{metricId}/time-series\n\
  \  method: get\n  operationId: getMetricTimeSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/metric-time-series\n  method: post\n  operationId: queryMetricTimeSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/metric-quarterly-values\n  method: post\n  operationId: queryMetricQuarterlyValues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/valuation-daily-changes\n  method: post\n  operationId: queryValuationDailyChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/metrics/{metricId}/provenance\n\
  \  method: get\n  operationId: getMetricProvenance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/metrics/{metricId}/segment-breakdown\n  method: get\n  operationId: getMetricSegmentBreakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/metrics/{metricId}/decomposition\n  method: get\n  operationId: getMetricDecomposition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/dimensions/{dimension}\n  method: get\n  operationId: getMetricDimension\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/dimensions/{dimension}/hierarchy\n\
  \  method: get\n  operationId: getSegmentHierarchy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/dimensions/{dimension}/segments/{segmentSlug}\n  method: get\n  operationId: getMetricSegment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filings/search/catalog\n  method: post\n  operationId: searchFilingCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filings/search/text\n  method: post\n  operationId: searchFilingText\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filings/search/occurrences\n  method: post\n  operationId:\
  \ searchFilingOccurrences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filings/content-policy\n  method: get\n  operationId: getFilingContentPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filings/extractions\n  method: post\n  operationId: listFilingExtractions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filings/company/history\n  method: post\n  operationId: getFilingHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filings/company/registrations\n  method: post\n  operationId: getFilingRegistrations\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filings/company/recent\n  method: post\n  operationId: getRecentFilings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filings/{accessionNumber}\n  method: get\n  operationId: getFiling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filings/{accessionNumber}/reader\n  method: get\n  operationId: getFilingReader\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filings/{accessionNumber}/source\n  method: get\n  operationId: getFilingSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/filings/{accessionNumber}/document-url\n  method: get\n  operationId: getFilingDocumentUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filings/document-markdown\n  method: post\n  operationId: getFilingDocumentMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/screening/companies/search\n  method: post\n  operationId: screenCompanies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{ticker}/snapshot\n  method: get\n  operationId: companySnapshot\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/screening/companies/snapshots\n  method: post\n  operationId: companySnapshots\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/screening/companies/snapshots/{id}\n  method: get\n  operationId: companySnapshotById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/screening/companies/snapshots-by-id\n  method: post\n  operationId: companySnapshotsByIds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/screening/companies/core-metrics\n  method: get\n  operationId: companyCoreMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/screening/companies/facets\n  method: post\n  operationId: companyFacets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/screening/metrics/search\n  method: post\n  operationId: screenMetrics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/screening/metrics/{id}\n  method: get\n  operationId: metricSearchDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/screening/metrics/facets\n  method: post\n  operationId: metricFacets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/screening/companies/enrich\n  method: post\n  operationId: enrichCompanyRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/screening/metrics/enrich\n  method: post\n  operationId: enrichMetricRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{ticker}/earnings/{slug}/disclosure\n  method: get\n  operationId: getReportedEarningsDisclosure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies\n  method: get\n  operationId: listCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/lookup\n  method: get\n  operationId: lookupCompanies\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/resolve\n  method: get\n  operationId: resolveCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/market-cap\n  method: get\n  operationId: getCompanyMarketCap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/business-profile\n  method: get\n  operationId: getBusinessProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/competitors\n  method: get\n  operationId: getBusinessCompetitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/segment-metric-matches\n  method: get\n  operationId: getSegmentMetricMatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/opencapital-sh/agentic-access/opencapital-sh-agentic-access.yml
summary_line: 50 operations · 8 acting
tags:
- SEC Filings
- Financial Data
- Earnings
- Company screener
---
