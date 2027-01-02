---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 27
api_specs:
- filename: crawdar-com-account-api-openapi.yml
  format: yaml
  label: Crawdar Account API
  slug: crawdar-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawdar-com/openapi/crawdar-com-account-api-openapi.yml
- filename: crawdar-com-graph-api-openapi.yml
  format: yaml
  label: Crawdar Graph API
  slug: crawdar-com-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawdar-com/openapi/crawdar-com-graph-api-openapi.yml
- filename: crawdar-com-keys-api-openapi.yml
  format: yaml
  label: Crawdar Keys API
  slug: crawdar-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawdar-com/openapi/crawdar-com-keys-api-openapi.yml
- filename: crawdar-com-learning-api-openapi.yml
  format: yaml
  label: Crawdar Learning API
  slug: crawdar-com-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawdar-com/openapi/crawdar-com-learning-api-openapi.yml
- filename: crawdar-com-lists-api-openapi.yml
  format: yaml
  label: Crawdar Lists API
  slug: crawdar-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawdar-com/openapi/crawdar-com-lists-api-openapi.yml
- filename: crawdar-com-network-api-openapi.yml
  format: yaml
  label: Crawdar Network API
  slug: crawdar-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawdar-com/openapi/crawdar-com-network-api-openapi.yml
- filename: crawdar-com-pain-points-api-openapi.yml
  format: yaml
  label: Crawdar Pain Points API
  slug: crawdar-com-pain-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawdar-com/openapi/crawdar-com-pain-points-api-openapi.yml
- filename: crawdar-com-quality-benchmark-api-openapi.yml
  format: yaml
  label: Crawdar Quality Benchmark API
  slug: crawdar-com-quality-benchmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawdar-com/openapi/crawdar-com-quality-benchmark-api-openapi.yml
- filename: crawdar-com-sandbox-api-openapi.yml
  format: yaml
  label: Crawdar Sandbox API
  slug: crawdar-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawdar-com/openapi/crawdar-com-sandbox-api-openapi.yml
- filename: crawdar-com-search-api-openapi.yml
  format: yaml
  label: Crawdar Search API
  slug: crawdar-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawdar-com/openapi/crawdar-com-search-api-openapi.yml
- filename: crawdar-com-searches-api-openapi.yml
  format: yaml
  label: Crawdar Searches API
  slug: crawdar-com-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawdar-com/openapi/crawdar-com-searches-api-openapi.yml
- filename: crawdar-com-status-api-openapi.yml
  format: yaml
  label: Crawdar Status API
  slug: crawdar-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawdar-com/openapi/crawdar-com-status-api-openapi.yml
- filename: crawdar-com-workspaces-api-openapi.yml
  format: yaml
  label: Crawdar Workspaces API
  slug: crawdar-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawdar-com/openapi/crawdar-com-workspaces-api-openapi.yml
consequence_counts:
  physical: 4
  read: 27
  safety-critical: 3
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Crawdar Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/keys
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/v1/network/outcomes/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/network/verification
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/graph/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/network/applications/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/network/demands/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/network/providers/{id}
operation_count: 59
overview: 'Crawdar exposes 59 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 25 write, 4 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Crawdar
provider_slug: crawdar-com
slug: crawdar-com-agentic-access
source_filename: crawdar-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/crawdar-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 59\n  by_action_class:\n    connected: 27\n    acting: 32\n  by_consequence:\n    read: 27\n    write: 25\n    physical: 4\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /api/v1/account\n  method: get\n  operationId: getAccountUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/claim-key\n  method: post\n  operationId: claimLegacyKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lists\n  method: get\n  operationId: listProspectLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lists\n  method: post\n  operationId: createProspectList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lists/{id}\n  method: patch\n  operationId: renameProspectList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lists/{id}\n  method: delete\n  operationId: deleteProspectList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lists/{id}\n  method: get\n  operationId: readProspectList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lists/{id}\n  method: post\n  operationId: importSearchIntoList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/lists/{id}/refresh\n  method: post\n  operationId: refreshProspectList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lists/{id}/export\n  method: get\n  operationId: exportProspectList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces\n  method: get\n  operationId: listOpportunityWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces\n  method: post\n  operationId: createOpportunityWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/{id}\n  method: get\n  operationId: getOpportunityWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces/{id}\n  method: patch\n  operationId: updateOpportunityWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/{id}\n  method: delete\n  operationId: deleteOpportunityWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/{id}/research\n  method: post\n  operationId: researchOpportunityWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/{id}/export\n  method: get\n  operationId: exportOpportunityWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/demands\n  method: get\n  operationId: browseOwnerDemands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/v1/network/demands\n  method: post\n  operationId: createOwnerDemandDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/network/demands/{id}\n  method: get\n  operationId: getOwnerDemand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/demands/{id}\n  method: patch\n  operationId: changeOwnerDemand\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/network/providers\n  method: get\n  operationId: browseServiceProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/providers\n  method: post\n  operationId: createProviderDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/network/providers/{id}\n  method: get\n  operationId: getProviderProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/providers/{id}\n  method: patch\n  operationId: changeProviderProfile\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/network/verification\n  method: get\n  operationId: listOwnWebsiteVerifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/verification\n  method: post\n  operationId: verifyWebsiteControl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/network/applications\n \
  \ method: get\n  operationId: listOwnNetworkApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/applications\n  method: post\n  operationId: applyToOwnerDemand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/network/applications/{id}\n  method: get\n  operationId: getOwnNetworkApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/applications/{id}\n  method: patch\n  operationId: reviewNetworkApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/network/applications/{id}/messages\n  method: get\n  operationId: readAcceptedApplicationMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/applications/{id}/messages\n  method: post\n  operationId: writeAcceptedApplicationMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/network/outcomes\n  method: get\n  operationId: readNetworkOutcomes\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/outcomes\n  method: post\n  operationId: proposeNetworkOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/network/outcomes/{id}\n  method: patch\n  operationId: reviewNetworkOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/network/matches\n  method: get\n  operationId: matchDemandProviders\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/reports\n  method: post\n  operationId: reportNetworkRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/graph\n  method: get\n  operationId: searchProblemGraph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/graph\n  method: post\n  operationId: contributeProblemGraph\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/graph/mine\n  method: get\n  operationId: listOwnGraphContributions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/graph/{id}\n  method: patch\n  operationId: withdrawGraphContribution\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/learning\n  method: get\n  operationId: getOpportunityLearning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/learning\n  method: post\n  operationId: recordOpportunityFeedback\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/learning/{id}\n  method: delete\n  operationId: retractOpportunityFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pain-points\n  method: post\n  operationId: scanReviewPainPoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: post\n  operationId: searchBusinesses\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: delete\n  operationId: revokeAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/keys\n  method: post\n  operationId: createAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys\n  method: get\n  operationId: getAgentKeyUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/searches\n  method: post\n  operationId: startLeadSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/searches/{id}\n  method: get\n  operationId: getLeadSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/searches/{id}/refine\n  method: post\n  operationId: refineLeadSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/searches/{id}/retry\n\
  \  method: post\n  operationId: retryLeadSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/searches/{id}/cancel\n  method: post\n  operationId: cancelLeadSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sandbox/search\n  method: post\n  operationId: sandboxBusinesses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/status\n  method: get\n  operationId: getServiceStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/quality-benchmark\n  method: get\n  operationId: getQualityBenchmark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/searches/{id}/export\n  method: get\n  operationId: exportLeadSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/crawdar-com/agentic-access/crawdar-com-agentic-access.yml
summary_line: 59 operations · 32 acting · 3 human-in-the-loop
tags:
- Company
- Business Research
- Lead Generation
- Customer Reviews
- Sales Prospecting
- MCP
- AI Agents
---
