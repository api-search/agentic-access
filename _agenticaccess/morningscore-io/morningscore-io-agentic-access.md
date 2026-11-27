---
acting_count: 30
action_class_counts:
  acting: 30
  connected: 42
api_specs:
- filename: morningscore-io-ai-api-openapi.yml
  format: yaml
  label: Morningscore AI API
  slug: morningscore-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-ai-api-openapi.yml
- filename: morningscore-io-competitors-api-openapi.yml
  format: yaml
  label: Morningscore Competitors API
  slug: morningscore-io-competitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-competitors-api-openapi.yml
- filename: morningscore-io-domains-api-openapi.yml
  format: yaml
  label: Morningscore Domains API
  slug: morningscore-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-domains-api-openapi.yml
- filename: morningscore-io-geohealth-api-openapi.yml
  format: yaml
  label: Morningscore Geo Health API
  slug: morningscore-io-geohealth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-geohealth-api-openapi.yml
- filename: morningscore-io-health-api-openapi.yml
  format: yaml
  label: Morningscore Health API
  slug: morningscore-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-health-api-openapi.yml
- filename: morningscore-io-keywords-api-openapi.yml
  format: yaml
  label: Morningscore Keywords API
  slug: morningscore-io-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-keywords-api-openapi.yml
- filename: morningscore-io-links-api-openapi.yml
  format: yaml
  label: Morningscore Links API
  slug: morningscore-io-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-links-api-openapi.yml
- filename: morningscore-io-missions-api-openapi.yml
  format: yaml
  label: Morningscore Missions API
  slug: morningscore-io-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-missions-api-openapi.yml
- filename: morningscore-io-mschat-api-openapi.yml
  format: yaml
  label: Morningscore Ms Chat API
  slug: morningscore-io-mschat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-mschat-api-openapi.yml
- filename: morningscore-io-other-api-openapi.yml
  format: yaml
  label: Morningscore Other API
  slug: morningscore-io-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-other-api-openapi.yml
- filename: morningscore-io-pagebooster-api-openapi.yml
  format: yaml
  label: Morningscore Page Booster API
  slug: morningscore-io-pagebooster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-pagebooster-api-openapi.yml
- filename: morningscore-io-reports-api-openapi.yml
  format: yaml
  label: Morningscore Reports API
  slug: morningscore-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-reports-api-openapi.yml
- filename: morningscore-io-searchconsole-api-openapi.yml
  format: yaml
  label: Morningscore Search Console API
  slug: morningscore-io-searchconsole-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-searchconsole-api-openapi.yml
- filename: morningscore-io-writer-api-openapi.yml
  format: yaml
  label: Morningscore Writer API
  slug: morningscore-io-writer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morningscore-io/openapi/morningscore-io-writer-api-openapi.yml
consequence_counts:
  physical: 1
  read: 42
  safety-critical: 1
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Morningscore Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/ms-chat/wordpress/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/feedback
operation_count: 72
overview: 'Morningscore exposes 72 API operations that an AI agent could call, of which 30 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read, 28 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Morningscore
provider_slug: morningscore-io
slug: morningscore-io-agentic-access
source_filename: morningscore-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/morningscore-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 72\n  by_action_class:\n    connected: 42\n    acting: 30\n  by_consequence:\n    read: 42\n    write: 28\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/domains\n  method: get\n  operationId: domains.getDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains\n  method: post\n  operationId: domains.addDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{domainId}\n  method: get\n  operationId: domains.getDomainDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains/{domainId}\n  method: delete\n  operationId: domains.removeDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{domainId}/activation-status\n  method: get\n  operationId: domains.getDomainActivationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/domains/{domainId}/website-summary\n  method: get\n  operationId: domains.getWebsiteSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domainId}/morningscore-history\n  method: get\n  operationId: domains.getScoreHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains/{domainId}/competitors\n  method: get\n  operationId: competitors.getCompetitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains/{domainId}/competitors\n  method: post\n  operationId: competitors.addCompetitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{domainId}/refdomains-competitors\n  method: get\n  operationId: competitors.getRefdomainsCompetitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains/{domainId}/suggested-competitors\n  method: get\n  operationId: competitors.getSuggestedCompetitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains/{domainId}/competitors/{competitorId}\n  method: delete\n  operationId: competitors.removeCompetitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domainId}/missions\n  method: get\n  operationId: missions.listMissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domainId}/missions\n  method: post\n  operationId: missions.createMission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domainId}/missions/{missionId}/archive\n  method: post\n  operationId: missions.archiveMission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/{domainId}/missions/{missionId}/unarchive\n  method: post\n  operationId: missions.unarchiveMission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domainId}/missions/{missionId}\n  method: delete\n  operationId: missions.deleteMission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domainId}/missions/{missionId}/check\n  method: post\n  operationId: missions.checkMission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domainId}/missions/{missionId}/check\n  method: get\n  operationId: missions.getMissionCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domainId}/missions/{missionId}/notes\n  method: get\n  operationId: missions.listMissionNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domainId}/missions/{missionId}/notes\n  method: post\n  operationId: missions.addMissionNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domain_id}/crawl-requests\n  method: get\n  operationId: health.getCrawlRequestTraces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/overall\n  method: get\n  operationId: health.getOnsiteOverall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/issues\n  method: get\n  operationId: health.getTaskIssues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/issues/ignore\n  method: post\n  operationId: health.ignoreIssues\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domain_id}/pages\n  method: get\n  operationId: health.getPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/ai-fix\n  method: post\n  operationId: health.getAiFix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ai-fix-status/{task_id}\n  method: get\n  operationId: health.getAiFixStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/crawler-ips\n  method: get\n  operationId: health.getCrawlerIps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits/status\n  method: get\n  operationId: other.getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feedback\n  method: post\n  operationId: other.sendFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domainId}/backlinks\n  method: get\n  operationId: links.getLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domainId}/keywords-v2\n  method: get\n  operationId: keywords.getKeywords\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domainId}/tracked-keywords\n  method: get\n  operationId: keywords.getTrackedKeywords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domainId}/tracked-keywords\n  method: post\n  operationId: keywords.addTrackedKeywords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domainId}/tracked-keywords\n  method: delete\n  operationId: keywords.removeTrackedKeywords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domainId}/keyword/{kw}\n  method: get\n  operationId: keywords.getKeywordDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domainId}/keyword-overlap\n  method: get\n  operationId: keywords.getKeywordOverlap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keywords/research\n  method: get\n  operationId: keywords.getKeywordResearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keywords/serp-overview\n  method: get\n  operationId: keywords.getSerpOverview\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains/{domainId}/keywords/live-serp\n  method: post\n  operationId: keywords.getLiveSerp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains/{domainId}/suggested-keywords\n  method: get\n  operationId: keywords.getSuggestedKeywords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domainId}/keywords/page-decision\n  method: post\n  operationId: keywords.decideKeywordPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/{domainId}/search-console/performance\n  method: get\n  operationId: searchConsole.getPerformance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/geo-score\n  method: get\n  operationId: ai.getGeoScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/geo-score/prompts\n  method: get\n  operationId: ai.getGeoScorePrompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/geo-score/calculate\n  method: post\n  operationId: ai.calculateGeoScore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domain_id}/ai/{provider}/tracker\n  method: get\n  operationId: ai.getProviderTracker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/ai/{provider}/tracker/summary\n  method: get\n  operationId: ai.getProviderTrackerSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/ai/{provider}/tracker/prompts/{prompt_id}\n  method: get\n  operationId: ai.getProviderTrackerPrompt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/ai/{provider}/tracker/folders\n  method: get\n  operationId: ai.getProviderTrackerFolders\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/ai/tracker/suggestions\n  method: get\n  operationId: ai.getTrackerSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/ai/{provider}/tracked-prompts\n  method: post\n  operationId: ai.addProviderTrackedPrompts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domain_id}/ai/{provider}/tracked-prompts/{prompt_id}\n  method: delete\n  operationId: ai.removeProviderTrackedPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domain_id}/geo-health\n  method: get\n  operationId: geoHealth.getGeoHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/geo-health/generate\n  method: post\n  operationId: geoHealth.generateGeoHealth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domain_id}/articles\n  method: post\n  operationId: writer.generateArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{domain_id}/articles\n  method: get\n  operationId: writer.listArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{domain_id}/articles/{article_id}\n  method: get\n  operationId: writer.getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/page-booster/analyze\n  method: post\n  operationId: pageBooster.analyze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/page-booster/check/{check_type}\n\
  \  method: post\n  operationId: pageBooster.runCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/page-booster/status/{job_id}\n  method: get\n  operationId: pageBooster.getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ms-chat/session-identity\n  method: get\n  operationId: msChat.sessionIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ms-chat/wordpress/connect-state\n  method: post\n  operationId: msChat.wpConnectState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ms-chat/agent-authorization/status\n  method: post\n  operationId: msChat.agentAuthorizationStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ms-chat/verify-state\n  method: post\n  operationId: msChat.verifyState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ms-chat/wp/register\n  method: post\n  operationId: msChat.wpRegister\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ms-chat/wp/unregister\n  method: post\n  operationId: msChat.wpUnregister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ms-chat/confirm\n  method: post\n  operationId: msChat.wpConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/ms-chat/wordpress/revoke\n  method: post\n  operationId: msChat.wpAgentRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/ms-chat/wordpress/authorization-status\n  method: post\n  operationId: msChat.wpAgentAuthorizationStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{domainId}/report-data\n  method: post\n  operationId: reports.getReportData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/morningscore-io/agentic-access/morningscore-io-agentic-access.yml
summary_line: 72 operations · 30 acting · 1 human-in-the-loop
tags:
- SEO
- Marketing
- Growth
- Artificial Intelligence
- Denmark
---
