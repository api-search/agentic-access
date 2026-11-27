---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 38
api_specs:
- filename: preqin-active-user-subscription-info-api-openapi.yml
  format: yaml
  label: Preqin Active User Subscription Info API
  slug: preqin-active-user-subscription-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-active-user-subscription-info-api-openapi.yml
- filename: preqin-connect-api-openapi.yml
  format: yaml
  label: Preqin Connect API
  slug: preqin-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-connect-api-openapi.yml
- filename: preqin-deal-api-openapi.yml
  format: yaml
  label: Preqin Deal API
  slug: preqin-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-deal-api-openapi.yml
- filename: preqin-fund-api-openapi.yml
  format: yaml
  label: Preqin Fund API
  slug: preqin-fund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-fund-api-openapi.yml
- filename: preqin-fund-manager-api-openapi.yml
  format: yaml
  label: Preqin Fund Manager API
  slug: preqin-fund-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-fund-manager-api-openapi.yml
- filename: preqin-fund-performance-api-openapi.yml
  format: yaml
  label: Preqin Fund Performance API
  slug: preqin-fund-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-fund-performance-api-openapi.yml
- filename: preqin-investment-consultant-api-openapi.yml
  format: yaml
  label: Preqin Investment Consultant API
  slug: preqin-investment-consultant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-investment-consultant-api-openapi.yml
- filename: preqin-investor-api-openapi.yml
  format: yaml
  label: Preqin Investor API
  slug: preqin-investor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-investor-api-openapi.yml
- filename: preqin-investor-commitment-add-on-api-openapi.yml
  format: yaml
  label: Preqin Investor Commitment (Add-on) API
  slug: preqin-investor-commitment-add-on-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-investor-commitment-add-on-api-openapi.yml
- filename: preqin-news-api-openapi.yml
  format: yaml
  label: Preqin News API
  slug: preqin-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-news-api-openapi.yml
- filename: preqin-service-provider-api-openapi.yml
  format: yaml
  label: Preqin Service Provider API
  slug: preqin-service-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preqin/openapi/preqin-service-provider-api-openapi.yml
consequence_counts:
  read: 38
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Preqin Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 40
overview: 'Preqin exposes 40 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Preqin
provider_slug: preqin
slug: preqin-agentic-access
source_filename: preqin-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/preqin-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    acting: 2\n    connected: 38\n  by_consequence:\n    write: 2\n    read: 38\n  human_in_the_loop_required: 0\noperations:\n- path: /connect/token\n  method: post\n  operationId: Connect_Post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/refresh_token\n  method: post\n  operationId: Connect_Post2\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/Deal\n  method: get\n  operationId: Deal_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Deal/ServiceProvider\n  method: get\n  operationId: Deal_ServiceProvider\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Fund\n  method: get\n  operationId: Fund_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Fund/ServiceProvider\n  method: get\n  operationId: Fund_ServiceProvider\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Fund/Investor\n  method: get\n  operationId: Fund_Investor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/FundManager\n  method: get\n  operationId: FundManager_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/FundManager/Contact\n  method: get\n  operationId: FundManager_Contact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/FundManager/address\n  method: get\n  operationId: FundManager_Address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/FundManager/deals\n  method: get\n  operationId: FundManager_Deals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/FundPerformance/pe/{fundId}\n  method: get\n  operationId: FundPerformance_GetPE\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/FundPerformance/pd/{fundId}\n  method: get\n  operationId: FundPerformance_GetPD\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/FundPerformance/re/{fundId}\n  method: get\n  operationId: FundPerformance_GetRE\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/FundPerformance/inf/{fundId}\n\
  \  method: get\n  operationId: FundPerformance_GetINF\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/FundPerformance/nr/{fundId}\n  method: get\n  operationId: FundPerformance_GetNR\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/FundPerformance/hf/{fundId}\n  method: get\n  operationId: FundPerformance_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/FundPerformance/aum/hf/{fundId}\n  method: get\n  operationId: FundPerformance_Aum\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/FundPerformance/fundmetrics\n  method: get\n  operationId: FundPerformance_fundmetrics\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/FundPerformance/cashflow\n  method: get\n  operationId: FundPerformance_cashflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/InvestmentConsultant\n  method: get\n  operationId: InvestmentConsultant_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/InvestmentConsultant/Contact\n  method: get\n  operationId: InvestmentConsultant_Contact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/InvestmentConsultant/address\n  method: get\n  operationId: InvestmentConsultant_Address\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/InvestmentConsultant/knownclients\n  method: get\n  operationId: InvestmentConsultant_KnownClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/investor/commitment/pe/{investorId}\n  method: get\n  operationId: InvestorCommitment_CommitmentPE\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/investor/commitment/pd/{investorId}\n  method: get\n  operationId: InvestorCommitment_CommitmentPD\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/investor/commitment/re/{investorId}\n  method: get\n  operationId: InvestorCommitment_CommitmentRE\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/investor/commitment/inf/{investorId}\n  method: get\n  operationId: InvestorCommitment_CommitmentINF\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/investor/commitment/nr/{investorId}\n  method: get\n  operationId: InvestorCommitment_CommitmentNR\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/investor/commitment/hf/{investorId}\n  method: get\n  operationId: InvestorCommitment_CommitmentHF\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Investor\n  method: get\n  operationId: Investor_Get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Investor/Contact\n  method: get\n  operationId: Investor_Contact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Investor/address\n  method: get\n  operationId: Investor_Address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/News\n  method: get\n  operationId: News_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ServiceProvider\n  method: get\n  operationId: ServiceProvider_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/ServiceProvider/Deals\n  method: get\n  operationId: ServiceProvider_Deals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ServiceProvider/Funds\n  method: get\n  operationId: ServiceProvider_Funds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ServiceProvider/Contact\n  method: get\n  operationId: ServiceProvider_Contact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ServiceProvider/address\n  method: get\n  operationId: ServiceProvider_Address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/package\n  method: get\n  operationId:\
  \ UserInfo_UserEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/preqin/agentic-access/preqin-agentic-access.yml
summary_line: 40 operations · 2 acting
tags:
- Company
- Alternative Assets
- Data
- Analytics
- Private Markets
- Research
---
