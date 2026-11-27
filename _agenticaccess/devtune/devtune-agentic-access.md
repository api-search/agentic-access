---
acting_count: 89
action_class_counts:
  acting: 89
  connected: 96
api_specs:
- filename: devtune-accuracy-api-openapi.yml
  format: yaml
  label: DevTune Accuracy API
  slug: devtune-accuracy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-accuracy-api-openapi.yml
- filename: devtune-actions-api-openapi.yml
  format: yaml
  label: DevTune Actions API
  slug: devtune-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-actions-api-openapi.yml
- filename: devtune-adoption-api-openapi.yml
  format: yaml
  label: DevTune Adoption API
  slug: devtune-adoption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-adoption-api-openapi.yml
- filename: devtune-agent-picks-api-openapi.yml
  format: yaml
  label: DevTune Agent Picks API
  slug: devtune-agent-picks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-agent-picks-api-openapi.yml
- filename: devtune-agent-registration-api-openapi.yml
  format: yaml
  label: DevTune Agent registration API
  slug: devtune-agent-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-agent-registration-api-openapi.yml
- filename: devtune-agents-api-openapi.yml
  format: yaml
  label: DevTune Agents API
  slug: devtune-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-agents-api-openapi.yml
- filename: devtune-ai-traffic-api-openapi.yml
  format: yaml
  label: DevTune AI Traffic API
  slug: devtune-ai-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-ai-traffic-api-openapi.yml
- filename: devtune-audit-and-pages-api-openapi.yml
  format: yaml
  label: DevTune Audit and pages API
  slug: devtune-audit-and-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-audit-and-pages-api-openapi.yml
- filename: devtune-citations-api-openapi.yml
  format: yaml
  label: DevTune Citations API
  slug: devtune-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-citations-api-openapi.yml
- filename: devtune-connection-and-usage-api-openapi.yml
  format: yaml
  label: DevTune Connection and usage API
  slug: devtune-connection-and-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-connection-and-usage-api-openapi.yml
- filename: devtune-content-gaps-api-openapi.yml
  format: yaml
  label: DevTune Content gaps API
  slug: devtune-content-gaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-content-gaps-api-openapi.yml
- filename: devtune-dex-api-openapi.yml
  format: yaml
  label: DevTune Dex API
  slug: devtune-dex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-dex-api-openapi.yml
- filename: devtune-library-and-knowledge-api-openapi.yml
  format: yaml
  label: DevTune Library and Knowledge API
  slug: devtune-library-and-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-library-and-knowledge-api-openapi.yml
- filename: devtune-positioning-api-openapi.yml
  format: yaml
  label: DevTune Positioning API
  slug: devtune-positioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-positioning-api-openapi.yml
- filename: devtune-prompts-and-topics-api-openapi.yml
  format: yaml
  label: DevTune Prompts and topics API
  slug: devtune-prompts-and-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-prompts-and-topics-api-openapi.yml
- filename: devtune-results-api-openapi.yml
  format: yaml
  label: DevTune Results API
  slug: devtune-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-results-api-openapi.yml
- filename: devtune-setup-api-openapi.yml
  format: yaml
  label: DevTune Setup API
  slug: devtune-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-setup-api-openapi.yml
- filename: devtune-visibility-api-openapi.yml
  format: yaml
  label: DevTune Visibility API
  slug: devtune-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-visibility-api-openapi.yml
- filename: devtune-webhooks-api-openapi.yml
  format: yaml
  label: DevTune Webhooks API
  slug: devtune-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devtune/openapi/devtune-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 96
  safety-critical: 3
  write: 84
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: DevTune Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /projects/{projectId}/agent-picks/schedule
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /projects/{projectId}/connection/key
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /projects/{projectId}/traffic/sensors/edge-middleware/ingest-key/revoke-previous
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /projects/{projectId}/agents/dex/threads/{threadId}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /projects/{projectId}/agents/runs/{runId}/follow-ups
operation_count: 185
overview: 'DevTune exposes 185 API operations that an AI agent could call, of which 89 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 96 read, 84 write, 2 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DevTune
provider_slug: devtune
slug: devtune-agentic-access
source_filename: devtune-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/devtune-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 185\n  by_action_class:\n    connected: 96\n    acting: 89\n  by_consequence:\n    read: 96\n    write: 84\n    safety-critical: 3\n    physical: 2\n  human_in_the_loop_required: 3\noperations:\n- path: /projects/{projectId}/prompt-set-analysis\n  method: get\n  operationId: getPromptSetAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/prompt-set-analysis\n  method: post\n  operationId: startPromptSetAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/prompt-set-analysis/proposals\n  method: post\n  operationId: reviewPromptSetProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/pages/metrics\n  method: get\n  operationId: listUnifiedPageMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/pages/guard-rails\n  method: get\n  operationId: listPageGuardRails\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/pages/guard-rails\n  method: post\n  operationId: lockPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/pages/guard-rails\n  method: delete\n  operationId: unlockPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/positioning\n  method: get\n  operationId: getPositioning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/positioning/statements\n  method: get\n  operationId: listPositioningStatements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/positioning/statements/{statementId}/answers\n  method: get\n  operationId: listPositioningAnswers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/accuracy\n  method: get\n  operationId: getAccuracy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/accuracy/claims\n  method: get\n  operationId: listAccuracyClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/accuracy/claims/{groupId}\n  method: get\n  operationId: getAccuracyClaim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/accuracy/contradictions\n  method: get\n  operationId: listAccuracyContradictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/accuracy/contradictions/{sentenceKey}\n  method: get\n  operationId: getAccuracyContradiction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/accuracy/decisions\n  method: get\n  operationId: listAccuracyDecisions\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agent-picks/settings\n  method: patch\n  operationId: updateAgentPicksSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agent-picks/summary\n  method: get\n  operationId: getAgentPicksSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agent-picks/runs\n  method: get\n  operationId: listAgentPicksRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agent-picks/tests/{testId}/runs/{runId}\n\
  \  method: get\n  operationId: getAgentPicksRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agent-picks/runs/{runId}/trace\n  method: get\n  operationId: getAgentPicksRunTrace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agent-picks/tests/quote\n  method: post\n  operationId: quoteAgentPicksTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agent-picks/tests\n  method: post\n  operationId: startAgentPicksTest\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agent-picks/tests/{testId}\n  method: delete\n  operationId: cancelAgentPicksTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agent-picks/uploads\n  method: post\n  operationId: createAgentPicksUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agent-picks/uploads/{runId}\n\
  \  method: get\n  operationId: getAgentPicksUpload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agent-picks/uploads/{runId}\n  method: delete\n  operationId: deleteAgentPicksUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agent-picks/series/{seriesKey}\n  method: delete\n  operationId: deleteAgentPicksSeries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agent-picks/uploads/{runId}/complete\n\
  \  method: post\n  operationId: completeAgentPicksUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agent-picks/schedule\n  method: get\n  operationId: getAgentPicksSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agent-picks/schedule\n  method: put\n  operationId: enableAgentPicksSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agent-picks/schedule\n\
  \  method: delete\n  operationId: disableAgentPicksSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /projects/{projectId}/agent-picks/cells\n  method: get\n  operationId: getAgentPicksCells\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agent-picks/history\n  method: get\n  operationId: getAgentPicksHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agent-picks/actions\n  method: get\n  operationId: getAgentPicksActions\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agent-picks/test\n  method: get\n  operationId: getAgentPicksPaidTest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agent-picks/starter-test\n  method: get\n  operationId: getAgentPicksStarterTest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agent-picks/starter-test\n  method: post\n  operationId: startAgentPicksStarterTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /projects/{projectId}/agent-picks/setup\n  method: get\n  operationId: listAgentPicksSetups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agent-picks/setup\n  method: put\n  operationId: saveAgentPicksSetup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agent-picks/setup\n  method: delete\n  operationId: clearAgentPicksSetup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /projects/{projectId}/agent-picks/job/draft\n  method: post\n  operationId: draftAgentPicksJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agent-picks/tools/draft\n  method: post\n  operationId: draftAgentPicksTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agent-picks/job\n  method: put\n  operationId: saveAgentPicksJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/audit/summary\n  method: get\n  operationId: getAuditSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/audit/extraction\n  method: get\n  operationId: getAuditExtraction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/audit/retrieval-intent\n  method: post\n  operationId: changeRetrievalIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /projects/{projectId}/audit/findings\n  method: get\n  operationId: listAuditFindings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/audit/findings/dismissal\n  method: post\n  operationId: changeAuditFindingDismissal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/audit/findings/action\n  method: post\n  operationId: createActionFromAuditFinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /projects/{projectId}/audit/eligibility\n  method: get\n  operationId: getGoogleEligibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/outcomes/changes\n  method: get\n  operationId: listContentChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/outcomes/page-tracking\n  method: get\n  operationId: getPublishedPageTracking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/outcomes/changes/attach\n  method: post\n  operationId: attachOutcomeUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/outcomes/changes/claim\n  method: post\n  operationId: claimContentChange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/outcomes/changes/unclaim\n  method: post\n  operationId: unclaimContentChange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/outcomes/ledger\n  method: get\n  operationId: listOutcomesLedger\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/traffic/recent-answer-fetches\n  method: get\n  operationId: listRecentAnswerFetches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/traffic/visits-per-answer-fetch\n  method: get\n  operationId: getVisitsPerAnswerFetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/traffic/referrals\n  method: get\n  operationId: listAiReferrals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/traffic/coding-agents\n  method: get\n  operationId: getTrafficCodingAgents\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/traffic/sensors\n  method: get\n  operationId: getTrafficSensors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/traffic/sensors/ga4/{connectionId}\n  method: delete\n  operationId: disconnectGa4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/traffic/sensors/edge-middleware/ingest-key/rotate\n  method: post\n  operationId: rotateTrafficIngestKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/traffic/sensors/edge-middleware/ingest-key/revoke-previous\n  method: post\n  operationId: revokePreviousTrafficIngestKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /projects/{projectId}/traffic/sensors/cloudflare/sources\n  method: post\n  operationId: saveCloudflareSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/traffic/sensors/cloudflare/hostnames\n  method: post\n  operationId: saveCloudflareHostname\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/traffic/sensors/cloudflare/hostnames/{connectionId}\n  method: patch\n  operationId: updateCloudflareHostname\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/traffic/sensors/cloudflare/hostnames/{connectionId}\n  method: delete\n  operationId: deleteCloudflareHostname\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/traffic/sensors/search-console/{connectionId}\n  method: delete\n  operationId: disconnectSearchConsole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/traffic/referral-hosts\n  method: get\n  operationId: listTrafficReferralHosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/traffic/404-demand\n  method:\
  \ get\n  operationId: getTraffic404Demand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/traffic/direct-lift\n  method: get\n  operationId: getDirectLift\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agents\n  method: get\n  operationId: listManagedAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agents\n  method: post\n  operationId: createCustomAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /projects/{projectId}/agents/runs\n  method: get\n  operationId: listManagedAgentRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agents/runs/{runId}\n  method: get\n  operationId: getManagedAgentRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agents/runs/{runId}/review\n  method: post\n  operationId: reviewManagedAgentRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agents/runs/{runId}/follow-ups\n  method: post\n  operationId: sendManagedAgentFollowUp\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agents/dex/threads\n  method: get\n  operationId: listDexConversationThreads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agents/dex/threads\n  method: post\n  operationId: startDexConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agents/dex/threads/{threadId}\n\
  \  method: delete\n  operationId: deleteDexConversationThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agents/dex/threads/{threadId}\n  method: patch\n  operationId: renameDexConversationThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agents/dex/threads/{threadId}/messages\n  method: get\n  operationId: getDexConversationEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /projects/{projectId}/agents/dex/threads/{threadId}/messages\n  method: post\n  operationId: sendDexConversationMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agents/dex/threads/{threadId}/handoffs\n  method: get\n  operationId: listDexHandoffs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agents/dex/threads/{threadId}/handoffs\n  method: post\n  operationId: decideDexHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agents/dex/threads/{threadId}/memory\n  method: post\n  operationId: decideDexMemory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agents/{agentKey}\n  method: patch\n  operationId: updateCustomAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agents/{agentKey}\n  method: delete\n  operationId: archiveCustomAgent\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agents/{agentKey}/restore\n  method: post\n  operationId: restoreCustomAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agents/{agentKey}/schedule\n  method: put\n  operationId: setAgentSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /projects/{projectId}/agents/{agentKey}/schedule\n  method: delete\n  operationId: turnOffAgentSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/agents/{agentKey}/runs\n  method: post\n  operationId: triggerManagedAgentRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/visibility/response-history\n  method: get\n  operationId: listVisibilityResponseHistory\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/visibility/topics\n  method: get\n  operationId: listTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/visibility/topics\n  method: post\n  operationId: createTopic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/visibility/topics/{topicId}\n  method: patch\n  operationId: updateTopic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/visibility/topics/{topicId}\n  method: delete\n  operationId: deleteTopic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/visibility/prompts\n  method: get\n  operationId: listPrompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/visibility/prompts\n  method: post\n  operationId: createPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/visibility/prompts/{promptId}\n  method: patch\n  operationId: updatePrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/visibility/prompts/{promptId}\n  method: delete\n  operationId: deletePrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (55 KB total) ---\n# Full source: https://artifacts.apis.io/devtune/agentic-access/devtune-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/devtune/agentic-access/devtune-agentic-access.yml
summary_line: 185 operations · 89 acting · 3 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Search
- Analytics
- Platform
---
