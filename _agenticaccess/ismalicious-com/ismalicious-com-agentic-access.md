---
acting_count: 48
action_class_counts:
  acting: 48
  connected: 130
api_specs:
- filename: ismalicious-com-action-center-api-openapi.yml
  format: yaml
  label: isMalicious Action Center API
  slug: ismalicious-com-action-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-action-center-api-openapi.yml
- filename: ismalicious-com-alerts-api-openapi.yml
  format: yaml
  label: isMalicious Alerts API
  slug: ismalicious-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-alerts-api-openapi.yml
- filename: ismalicious-com-blocklist-api-openapi.yml
  format: yaml
  label: isMalicious Blocklist API
  slug: ismalicious-com-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-blocklist-api-openapi.yml
- filename: ismalicious-com-briefs-api-openapi.yml
  format: yaml
  label: isMalicious Briefs API
  slug: ismalicious-com-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-briefs-api-openapi.yml
- filename: ismalicious-com-cases-api-openapi.yml
  format: yaml
  label: isMalicious Cases API
  slug: ismalicious-com-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-cases-api-openapi.yml
- filename: ismalicious-com-check-api-openapi.yml
  format: yaml
  label: isMalicious Check API
  slug: ismalicious-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-check-api-openapi.yml
- filename: ismalicious-com-cve-api-openapi.yml
  format: yaml
  label: isMalicious Cve API
  slug: ismalicious-com-cve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-cve-api-openapi.yml
- filename: ismalicious-com-gate-api-openapi.yml
  format: yaml
  label: isMalicious Gate API
  slug: ismalicious-com-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-gate-api-openapi.yml
- filename: ismalicious-com-mail-api-openapi.yml
  format: yaml
  label: isMalicious Mail API
  slug: ismalicious-com-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-mail-api-openapi.yml
- filename: ismalicious-com-monitoring-api-openapi.yml
  format: yaml
  label: isMalicious Monitoring API
  slug: ismalicious-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-monitoring-api-openapi.yml
- filename: ismalicious-com-platform-api-openapi.yml
  format: yaml
  label: isMalicious Platform API
  slug: ismalicious-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-platform-api-openapi.yml
- filename: ismalicious-com-ransomware-api-openapi.yml
  format: yaml
  label: isMalicious Ransomware API
  slug: ismalicious-com-ransomware-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-ransomware-api-openapi.yml
- filename: ismalicious-com-search-api-openapi.yml
  format: yaml
  label: isMalicious Search API
  slug: ismalicious-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-search-api-openapi.yml
- filename: ismalicious-com-stats-api-openapi.yml
  format: yaml
  label: isMalicious Stats API
  slug: ismalicious-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-stats-api-openapi.yml
- filename: ismalicious-com-submit-api-openapi.yml
  format: yaml
  label: isMalicious Submit API
  slug: ismalicious-com-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-submit-api-openapi.yml
- filename: ismalicious-com-surveillance-api-openapi.yml
  format: yaml
  label: isMalicious Surveillance API
  slug: ismalicious-com-surveillance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-surveillance-api-openapi.yml
- filename: ismalicious-com-taxii-api-openapi.yml
  format: yaml
  label: isMalicious Taxii API
  slug: ismalicious-com-taxii-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-taxii-api-openapi.yml
- filename: ismalicious-com-trust-api-openapi.yml
  format: yaml
  label: isMalicious Trust API
  slug: ismalicious-com-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-trust-api-openapi.yml
- filename: ismalicious-com-webhooks-api-openapi.yml
  format: yaml
  label: isMalicious Webhooks API
  slug: ismalicious-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismalicious-com/openapi/ismalicious-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 130
  safety-critical: 4
  write: 42
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: isMalicious Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /surveillance/components/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /surveillance/components/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /surveillance/sources/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /surveillance/sources/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /surveillance/policy/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /surveillance/policy/test
operation_count: 178
overview: 'isMalicious exposes 178 API operations that an AI agent could call, of which 48 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 130 read, 42 write, 2 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: isMalicious
provider_slug: ismalicious-com
slug: ismalicious-com-agentic-access
source_filename: ismalicious-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/ismalicious-com-openapi.json, openapi/ismalicious-com-openapi2.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 178\n  by_action_class:\n    connected: 130\n    acting: 48\n  by_consequence:\n    read: 130\n    write: 42\n    safety-critical: 4\n    physical: 2\n  human_in_the_loop_required: 4\noperations:\n- path: /action-center/overview\n  method: get\n  operationId: getActionCenterOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/trends\n  method: get\n  operationId: getAlertTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/{id}\n  method: patch\n  operationId: updateAlertStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blocklist/download/{filename}\n  method: get\n  operationId: downloadBlocklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blocklist/schedule\n  method: get\n  operationId: getBlocklistSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blocklist/stats\n  method: get\n  operationId: getBlocklistStats\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk/check\n  method: get\n  operationId: bulkCheckInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk/check\n  method: post\n  operationId: bulkCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases\n  method: get\n  operationId: listCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases\n  method: post\n  operationId: createCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{id}\n  method: patch\n  operationId: updateCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{id}/evidence\n  method: post\n  operationId: addCaseEvidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check\n  method: get\n  operationId: checkAll\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/certificates\n  method: get\n  operationId: checkCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/location\n  method: get\n  operationId: checkLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/password\n  method: post\n  operationId: checkPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check/reputation\n  method: get\n  operationId: checkReputation\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/stream\n  method: get\n  operationId: checkStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/tenant\n  method: get\n  operationId: checkTenant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/vulnerabilities\n  method: get\n  operationId: checkVulnerabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/whois\n  method: get\n  operationId: checkWhois\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve\n  method: get\n  operationId:\
  \ getCve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/attribution\n  method: get\n  operationId: getCveAttribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/exploited\n  method: get\n  operationId: listExploitedCves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/recent\n  method: get\n  operationId: getRecentCves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/resolve\n  method: get\n  operationId: resolveCveId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /cve/stats/epss\n  method: get\n  operationId: getCveEpssStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/stats/timeseries\n  method: get\n  operationId: getCveTimeseries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/{id}\n  method: get\n  operationId: getCveById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/{id}/affected\n  method: get\n  operationId: checkCveAffected\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/{id}/indicators\n  method: get\n  operationId: listCveIndicators\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edl/cve/{id}\n  method: get\n  operationId: getCveEdl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edl/exploited-cves\n  method: get\n  operationId: getExploitedCvesEdl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/quota\n  method: get\n  operationId: quota_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/scan\n  method: post\n  operationId: scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/url\n  method: get\n  operationId: url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indicator-context\n  method: post\n  operationId: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mail/scan\n  method: post\n  operationId: scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitoring/claim-pending\n\
  \  method: post\n  operationId: claim_pending\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/data-freshness\n  method: get\n  operationId: getDataFreshness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/data-ops/pipeline\n  method: get\n  operationId: getDataOpsPipeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pwned-passwords/range/{prefix}\n  method: get\n  operationId: pwnedPasswordRange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /ransomware/feed\n  method: get\n  operationId: getRansomwareFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ransomware/group-profile\n  method: get\n  operationId: getRansomwareGroupProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ransomware/groups\n  method: get\n  operationId: getRansomwareGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ransomware/live-quota\n  method: get\n  operationId: getRansomwareLiveQuota\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ransomware/press\n  method: get\n  operationId: getRansomwarePress\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ransomware/sector-risk\n  method: get\n  operationId: getRansomwareSectorRisk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ransomware/sector-risk/history\n  method: get\n  operationId: getRansomwareSectorRiskHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ransomware/sector-victims\n  method: get\n  operationId: getRansomwareSectorVictims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ransomware/stats\n  method: get\n  operationId: getRansomwareStats\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /risk-brief/latest\n  method: get\n  operationId: getLatestRiskBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: searchKeywords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: getPublicStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stream\n  method: get\n  operationId: alertStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submit\n  method: post\n  operationId: submitSources\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveillance/analyze\n  method: post\n  operationId: analyzeSurveillanceSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveillance/catalog/products\n  method: get\n  operationId: searchSurveillanceProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveillance/components/{id}\n  method: delete\n  operationId: deleteSurveillanceComponent\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveillance/components/{id}\n  method: patch\n  operationId: updateSurveillanceComponent\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /surveillance/exposure\n  method: get\n  operationId: getSurveillanceExposure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveillance/findings\n  method: get\n  operationId: listSurveillanceFindings\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveillance/findings/bulk-status\n  method: post\n  operationId: bulkUpdateSurveillanceFindings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveillance/findings/{id}\n  method: get\n  operationId: getSurveillanceFinding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveillance/findings/{id}\n  method: patch\n  operationId: updateSurveillanceFinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveillance/policy\n  method: get\n  operationId: getSurveillancePolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveillance/policy\n  method: put\n  operationId: putSurveillancePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveillance/policy/test\n  method: post\n  operationId: testSurveillancePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveillance/preview\n  method: post\n  operationId: previewSurveillance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveillance/quota\n  method: get\n  operationId: getSurveillanceQuota\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveillance/sources\n  method: get\n  operationId: listSurveillanceSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveillance/sources\n  method: post\n  operationId: createSurveillanceSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveillance/sources/{id}\n  method: get\n  operationId: getSurveillanceSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /surveillance/sources/{id}\n  method: delete\n  operationId: deleteSurveillanceSource\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /surveillance/sources/{id}\n  method: patch\n  operationId: updateSurveillanceSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveillance/sources/{id}/components\n  method: post\n  operationId: addSurveillanceComponents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /surveillance/sources/{id}/refresh\n  method: post\n  operationId: refreshSurveillanceSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /taxii\n  method: get\n  operationId: taxiiDiscovery\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /taxii/api-root\n  method: get\n  operationId: taxiiApiRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /taxii/api-root/collections\n  method: get\n  operationId: taxiiListCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /taxii/api-root/collections/{collectionId}\n  method: get\n  operationId: taxiiGetCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /taxii/api-root/collections/{collectionId}/manifest\n  method: get\n  operationId: taxiiGetManifest\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /taxii/api-root/collections/{collectionId}/objects\n  method: get\n  operationId: taxiiGetObjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /taxii/api-root/collections/{collectionId}/objects\n  method: post\n  operationId: taxiiAddObjects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /taxii/api-root/collections/{collectionId}/objects/{objectId}\n  method: get\n  operationId: taxiiGetObject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /taxii/api-root/collections/{collectionId}/objects/{objectId}/versions\n  method: get\n  operationId: taxiiGetObjectVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /taxii/api-root/status/{statusId}\n  method: get\n  operationId: taxiiGetStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trust/assessment/schema\n  method: get\n  operationId: getTrustAssessmentContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/webhooks/events\n  method: get\n  operationId: getWebhookEventCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /action-center/overview\n\
  \  method: get\n  operationId: getActionCenterOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/trends\n  method: get\n  operationId: getAlertTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/{id}\n  method: patch\n  operationId: updateAlertStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blocklist/download/{filename}\n  method: get\n  operationId: downloadBlocklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /blocklist/schedule\n  method: get\n  operationId: getBlocklistSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blocklist/stats\n  method: get\n  operationId: getBlocklistStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk/check\n  method: get\n  operationId: bulkCheckInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk/check\n  method: post\n  operationId: bulkCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /cases\n  method: get\n  operationId: listCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases\n  method: post\n  operationId: createCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{id}\n  method: patch\n  operationId: updateCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{id}/evidence\n  method: post\n  operationId: addCaseEvidence\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check\n  method: get\n  operationId: checkAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/certificates\n  method: get\n  operationId: checkCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/location\n  method: get\n  operationId: checkLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/password\n  method: post\n  operationId: checkPassword\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check/reputation\n  method: get\n  operationId: checkReputation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/stream\n  method: get\n  operationId: checkStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/tenant\n  method: get\n  operationId: checkTenant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/vulnerabilities\n  method: get\n  operationId: checkVulnerabilities\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check/whois\n  method: get\n  operationId: checkWhois\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve\n  method: get\n  operationId: getCve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/attribution\n  method: get\n  operationId: getCveAttribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/exploited\n  method: get\n  operationId: listExploitedCves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/recent\n  method: get\n  operationId: getRecentCves\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/resolve\n  method: get\n  operationId: resolveCveId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/stats/epss\n  method: get\n  operationId: getCveEpssStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/stats/timeseries\n  method: get\n  operationId: getCveTimeseries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/{id}\n  method: get\n  operationId: getCveById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/{id}/affected\n\
  \  method: get\n  operationId: checkCveAffected\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cve/{id}/indicators\n  method: get\n  operationId: listCveIndicators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edl/cve/{id}\n  method: get\n  operationId: getCveEdl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edl/exploited-cves\n  method: get\n  operationId: getExploitedCvesEdl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/quota\n  method: get\n  operationId: quota_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gate/scan\n  method: post\n  operationId: scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gate/url\n  method: get\n  operationId: url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indicator-context\n  method: post\n  operationId: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mail/scan\n  method: post\n  operationId: scan\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitoring/claim-pending\n  method: post\n  operationId: claim_pending\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/data-freshness\n  method: get\n  operationId: getDataFreshness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/data-ops/pipeline\n  method: get\n  operationId: getDataOpsPipeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (44 KB total) ---\n# Full source: https://artifacts.apis.io/ismalicious-com/agentic-access/ismalicious-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/ismalicious-com/agentic-access/ismalicious-com-agentic-access.yml
summary_line: 178 operations · 48 acting · 4 human-in-the-loop
tags:
- Company
- Threat Intelligence
- Cybersecurity
- STIX
- Threat Data
---
