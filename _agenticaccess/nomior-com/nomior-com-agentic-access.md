---
acting_count: 0
action_class_counts:
  connected: 91
api_specs:
- filename: nomior-com-alternative-data-api-openapi.yml
  format: yaml
  label: Nomior Alternative data API
  slug: nomior-com-alternative-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-alternative-data-api-openapi.yml
- filename: nomior-com-companies-api-openapi.yml
  format: yaml
  label: Nomior Companies API
  slug: nomior-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-companies-api-openapi.yml
- filename: nomior-com-filings-api-openapi.yml
  format: yaml
  label: Nomior Filings API
  slug: nomior-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-filings-api-openapi.yml
- filename: nomior-com-financials-api-openapi.yml
  format: yaml
  label: Nomior Financials API
  slug: nomior-com-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-financials-api-openapi.yml
- filename: nomior-com-government-api-openapi.yml
  format: yaml
  label: Nomior Government API
  slug: nomior-com-government-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-government-api-openapi.yml
- filename: nomior-com-insider-api-openapi.yml
  format: yaml
  label: Nomior Insider API
  slug: nomior-com-insider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-insider-api-openapi.yml
- filename: nomior-com-news-api-openapi.yml
  format: yaml
  label: Nomior News API
  slug: nomior-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-news-api-openapi.yml
- filename: nomior-com-people-api-openapi.yml
  format: yaml
  label: Nomior People API
  slug: nomior-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-people-api-openapi.yml
- filename: nomior-com-portfolios-api-openapi.yml
  format: yaml
  label: Nomior Portfolios API
  slug: nomior-com-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-portfolios-api-openapi.yml
- filename: nomior-com-reference-api-openapi.yml
  format: yaml
  label: Nomior Reference API
  slug: nomior-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-reference-api-openapi.yml
- filename: nomior-com-scores-api-openapi.yml
  format: yaml
  label: Nomior Scores API
  slug: nomior-com-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-scores-api-openapi.yml
- filename: nomior-com-screener-api-openapi.yml
  format: yaml
  label: Nomior Screener API
  slug: nomior-com-screener-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-screener-api-openapi.yml
- filename: nomior-com-tokens-api-openapi.yml
  format: yaml
  label: Nomior Tokens API
  slug: nomior-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-tokens-api-openapi.yml
consequence_counts:
  read: 91
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nomior Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 91
overview: 'Nomior exposes 91 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 91 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nomior
provider_slug: nomior-com
slug: nomior-com-agentic-access
source_filename: nomior-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/invest-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 91\n  by_action_class:\n    connected: 91\n  by_consequence:\n    read: 91\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/news\n  method: get\n  operationId: listMarketNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/changes\n  method: get\n  operationId: listNewsChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/bootstrap\n  method: get\n  operationId: bootstrapNewsStories\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/stories/{storyId}\n  method: get\n  operationId: getNewsStory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies\n  method: get\n  operationId: listCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resolve/companies\n  method: get\n  operationId: resolveCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/companies/{ticker}/price-targets\n  method: get\n  operationId: getCompanyPriceTargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph/slice\n  method: get\n  operationId: getGraphSlice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph/edge-evidence\n  method: get\n  operationId: getGraphEdgeEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/related\n  method: get\n  operationId: getRelatedCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/related.csv\n\
  \  method: get\n  operationId: exportRelatedCompaniesCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph/changes\n  method: get\n  operationId: getGraphChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph/lens\n  method: get\n  operationId: getGraphLens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph/themes\n  method: get\n  operationId: getGraphThemes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/scores\n  method: get\n  operationId: getCompanyScores\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/score-history\n  method: get\n  operationId: getCompanyScoreHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/portfolios\n  method: get\n  operationId: listDisclosedPortfolios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/portfolios/{portfolioId}/holdings\n  method: get\n  operationId: getPortfolioHoldings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reference/universe\n  method: get\n  operationId: listCoverageUniverses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/reference/sectors\n  method: get\n  operationId: listSectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reference/metrics\n  method: get\n  operationId: getMetricGlossary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tokens\n  method: get\n  operationId: listTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tokens/{tokenId}\n  method: get\n  operationId: getToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tokens/{tokenId}/scores\n  method: get\n  operationId: getTokenScores\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tokens/{tokenId}/onchain\n  method: get\n  operationId: getTokenOnchain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/screener\n  method: get\n  operationId: screenCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/insider-transactions\n  method: get\n  operationId: getCompanyInsiderTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/insider-markers\n  method: get\n  operationId: getCompanyInsiderMarkers\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insider-transactions\n  method: get\n  operationId: listInsiderTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insiders/{ownerCik}\n  method: get\n  operationId: getInsiderPerson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insiders/{ownerCik}/transactions\n  method: get\n  operationId: listInsiderPersonTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insiders\n  method: get\n  operationId: searchInsiders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/companies/{ticker}/financials\n  method: get\n  operationId: getCompanyFinancials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/income-flow\n  method: get\n  operationId: getCompanyIncomeFlow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/financial-evidence\n  method: get\n  operationId: getCompanyFinancialEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/estimates/history\n  method: get\n  operationId: getEstimateHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/prices\n  method: get\n  operationId: getPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quotes\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/price-patterns\n  method: get\n  operationId: getPricePatterns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals\n  method: get\n  operationId: getSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stream-events\n  method: get\n  operationId: getStreamEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reference/datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/datasets\n  method: get\n  operationId: getCompanyDatasetCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/dataset-events\n  method: get\n  operationId: getCompanyDatasetEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/institutional-ownership\n  method: get\n  operationId: getCompanyInstitutionalOwnership\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/companies/{ticker}/institutional-holders\n  method: get\n  operationId: listCompanyInstitutionalHolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/beneficial-owners\n  method: get\n  operationId: getCompanyBeneficialOwners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/beneficial-ownership/filings\n  method: get\n  operationId: listBeneficialOwnershipFilings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/beneficial-ownership/holders/{holderCik}/stakes\n  method: get\n  operationId: getHolderBeneficialStakes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/segments\n  method: get\n  operationId: getCompanySegmentRevenue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/segments/revenue-by-region\n  method: get\n  operationId: listCompaniesByRevenueRegion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/executive-compensation\n  method: get\n  operationId: getCompanyExecutiveCompensation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/executive-compensation\n  method: get\n  operationId: listExecutiveCompensation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/political-contributions\n  method: get\n  operationId: getCompanyPoliticalContributions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politicians\n  method: get\n  operationId: listPoliticians\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politicians/{politicianId}\n  method: get\n  operationId: getPolitician\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politicians/{politicianId}/committees\n  method: get\n  operationId: listPoliticianCommittees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/committees/{committeeId}/members\n  method: get\n  operationId: listCommitteeMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politicians/{politicianId}/donors\n  method: get\n  operationId: listPoliticianDonors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politicians/{politicianId}/bills\n  method: get\n  operationId: listPoliticianBills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/warn-notices\n  method: get\n  operationId: getCompanyWarnNotices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/warn-notices\n\
  \  method: get\n  operationId: listWarnNotices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/government-contracts\n  method: get\n  operationId: getCompanyGovernmentContracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/government-contracts/summary\n  method: get\n  operationId: getCompanyGovernmentContractSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/government-contracts\n  method: get\n  operationId: listGovernmentContracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politicians/{politicianId}/revolving-door\n\
  \  method: get\n  operationId: listPoliticianRevolvingDoor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/lobbying\n  method: get\n  operationId: getCompanyLobbying\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lobbying/activity\n  method: get\n  operationId: listLobbyingActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/congress-trades\n  method: get\n  operationId: getCompanyCongressTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politicians/{politicianId}/congress-trades\n  method: get\n  operationId:\
  \ listPoliticianCongressTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politicians/{politicianId}/congress-trade-returns\n  method: get\n  operationId: listPoliticianTradeReturns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/congress-trades\n  method: get\n  operationId: listCongressTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/short-interest\n  method: get\n  operationId: getCompanyShortInterest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/fails-to-deliver\n  method: get\n  operationId:\
  \ getCompanyFailsToDeliver\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/patents\n  method: get\n  operationId: getCompanyPatents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/patents\n  method: get\n  operationId: searchPatentActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/wikipedia-pageviews\n  method: get\n  operationId: getCompanyWikiPageviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attention/movers\n  method: get\n  operationId: listAttentionMovers\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/stock-splits\n  method: get\n  operationId: getCompanyStockSplits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stock-splits\n  method: get\n  operationId: listStockSplits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market/treasury-yield-curve\n  method: get\n  operationId: listTreasuryYieldCurve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people\n  method: get\n  operationId: searchPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/people/{personId}\n  method: get\n  operationId: getPerson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people/{personId}/events\n  method: get\n  operationId: getPersonEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market/conditions\n  method: get\n  operationId: getMarketConditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/etfs/{ticker}\n  method: get\n  operationId: getEtfProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes\n  method: get\n  operationId: getChanges\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/filings/{accession}\n  method: get\n  operationId: getFiling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/companies/{ticker}/scores\n  method: get\n  operationId: getCompanyScoresV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nomior-com/agentic-access/nomior-com-agentic-access.yml
summary_line: 91 operations
tags:
- Company
- Artificial Intelligence
- Data
- Finance
- Knowledge
---
