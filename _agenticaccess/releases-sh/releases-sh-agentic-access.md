---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 63
api_specs:
- filename: releases-sh-account-api-openapi.yml
  format: yaml
  label: Release Notes Index Account API
  slug: releases-sh-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-account-api-openapi.yml
- filename: releases-sh-authentication-api-openapi.yml
  format: yaml
  label: Release Notes Index Authentication API
  slug: releases-sh-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-authentication-api-openapi.yml
- filename: releases-sh-collections-api-openapi.yml
  format: yaml
  label: Release Notes Index Collections API
  slug: releases-sh-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-collections-api-openapi.yml
- filename: releases-sh-feedback-api-openapi.yml
  format: yaml
  label: Release Notes Index Feedback API
  slug: releases-sh-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-feedback-api-openapi.yml
- filename: releases-sh-listing-api-openapi.yml
  format: yaml
  label: Release Notes Index Listing API
  slug: releases-sh-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-listing-api-openapi.yml
- filename: releases-sh-lookups-api-openapi.yml
  format: yaml
  label: Release Notes Index Lookups API
  slug: releases-sh-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-lookups-api-openapi.yml
- filename: releases-sh-orgs-api-openapi.yml
  format: yaml
  label: Release Notes Index Orgs API
  slug: releases-sh-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-orgs-api-openapi.yml
- filename: releases-sh-overviews-api-openapi.yml
  format: yaml
  label: Release Notes Index Overviews API
  slug: releases-sh-overviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-overviews-api-openapi.yml
- filename: releases-sh-products-api-openapi.yml
  format: yaml
  label: Release Notes Index Products API
  slug: releases-sh-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-products-api-openapi.yml
- filename: releases-sh-recommendations-api-openapi.yml
  format: yaml
  label: Release Notes Index Recommendations API
  slug: releases-sh-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-recommendations-api-openapi.yml
- filename: releases-sh-related-api-openapi.yml
  format: yaml
  label: Release Notes Index Related API
  slug: releases-sh-related-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-related-api-openapi.yml
- filename: releases-sh-releases-api-openapi.yml
  format: yaml
  label: Release Notes Index Releases API
  slug: releases-sh-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-releases-api-openapi.yml
- filename: releases-sh-search-api-openapi.yml
  format: yaml
  label: Release Notes Index Search API
  slug: releases-sh-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-search-api-openapi.yml
- filename: releases-sh-site-api-openapi.yml
  format: yaml
  label: Release Notes Index Site API
  slug: releases-sh-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-site-api-openapi.yml
- filename: releases-sh-sources-api-openapi.yml
  format: yaml
  label: Release Notes Index Sources API
  slug: releases-sh-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-sources-api-openapi.yml
- filename: releases-sh-stats-api-openapi.yml
  format: yaml
  label: Release Notes Index Stats API
  slug: releases-sh-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-stats-api-openapi.yml
- filename: releases-sh-taxonomy-api-openapi.yml
  format: yaml
  label: Release Notes Index Taxonomy API
  slug: releases-sh-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-taxonomy-api-openapi.yml
- filename: releases-sh-webhooks-api-openapi.yml
  format: yaml
  label: Release Notes Index Webhooks API
  slug: releases-sh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-webhooks-api-openapi.yml
consequence_counts:
  read: 63
  safety-critical: 3
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Release Notes Index Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api-keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /me/publish-tokens/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /tokens/me
operation_count: 94
overview: 'Release Notes Index exposes 94 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 63 read, 28 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Release Notes Index
provider_slug: releases-sh
slug: releases-sh-agentic-access
source_filename: releases-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/releases-sh-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 94\n  by_action_class:\n    connected: 63\n    acting: 31\n  by_consequence:\n    read: 63\n    write: 28\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /site-notice\n  method: get\n  operationId: getSiteNotice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs\n  method: get\n\
  \  operationId: getOrgs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{slug}\n  method: get\n  operationId: getOrgsBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{slug}/manifest\n  method: get\n  operationId: getOrgsBySlugManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{slug}/collections\n  method: get\n  operationId: getOrgsBySlugCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{slug}/accounts\n  method: get\n  operationId: getOrgsBySlugAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{slug}/tags\n  method: get\n  operationId: getOrgsBySlugTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{slug}/releases\n  method: get\n  operationId: getOrgsBySlugReleases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  operationId: getProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{slug}/products\n  method: get\n  operationId: getOrgsBySlugProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{identifier}\n\
  \  method: get\n  operationId: getProductsByIdentifier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{orgSlug}/products/{productSlug}\n  method: get\n  operationId: getOrgsByOrgSlugProductsByProductSlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{identifier}/tags\n  method: get\n  operationId: getProductsByIdentifierTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{org}/resolve/{slug}\n  method: get\n  operationId: getOrgsByOrgResolveBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{slug}/collections\n  method: get\n\
  \  operationId: getProductsBySlugCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{orgSlug}/products/{productSlug}/collections\n  method: get\n  operationId: getOrgsByOrgSlugProductsByProductSlugCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /releases/latest\n  method: get\n  operationId: getReleasesLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /releases/{id}/coverage\n  method: get\n  operationId: getReleasesByIdCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources\n  method: get\n  operationId: getSources\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources/{slug}/releases/batch\n  method: post\n  operationId: postSourcesBySlugReleasesBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orgs/{orgSlug}/sources/{sourceSlug}/releases/batch\n  method: post\n  operationId: postOrgsByOrgSlugSourcesBySourceSlugReleasesBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sources/{slug}/releases\n  method: get\n  operationId: getSourcesBySlugReleases\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources/{slug}/changelog\n  method: get\n  operationId: getSourcesBySlugChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{orgSlug}/sources/{sourceSlug}/changelog\n  method: get\n  operationId: getOrgsByOrgSlugSourcesBySourceSlugChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources/{slug}\n  method: get\n  operationId: getSourcesBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{orgSlug}/sources/{sourceSlug}\n  method: get\n  operationId: getOrgsByOrgSlugSourcesBySourceSlug\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{orgSlug}/sources/{sourceSlug}/releases\n  method: get\n  operationId: getOrgsByOrgSlugSourcesBySourceSlugReleases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /releases/{id}\n  method: get\n  operationId: getReleasesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: getSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /related/releases\n  method: get\n  operationId: getRelatedReleases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /related/sources\n  method: get\n  operationId: getRelatedSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookups\n  method: post\n  operationId: postLookups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lookups/source-by-slug\n  method: get\n  operationId: getLookupsSourceBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookups/source-by-coordinate\n  method: get\n  operationId: getLookupsSourceByCoordinate\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookups/product-by-slug\n  method: get\n  operationId: getLookupsProductBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookups/by-domain\n  method: get\n  operationId: getLookupsByDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgs/{slug}/overview\n  method: get\n  operationId: getOrgsBySlugOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{slug}/overview\n  method: get\n  operationId: getProductsBySlugOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /feedback\n  method: post\n  operationId: postFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recommendations\n  method: post\n  operationId: postRecommendations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /categories\n  method: get\n  operationId: getCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories/{slug}\n  method: get\n  operationId: getCategoriesBySlug\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories/{slug}/releases\n  method: get\n  operationId: getCategoriesBySlugReleases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{slug}\n  method: get\n  operationId: getTagsBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections\n  method: get\n  operationId: getCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{slug}\n  method: get\n  operationId: getCollectionsBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /collections/{slug}/releases\n  method: get\n  operationId: getCollectionsBySlugReleases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{slug}/daily-summaries\n  method: get\n  operationId: getCollectionsBySlugDailySummaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{slug}/digests\n  method: get\n  operationId: getCollectionsBySlugDigests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{slug}/digests/latest\n  method: get\n  operationId: getCollectionsBySlugDigestsLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /collections/{slug}/digests/{weekStart}\n  method: get\n  operationId: getCollectionsBySlugDigestsByWeekStart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens/me\n  method: delete\n  operationId: deleteTokensMe\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api-keys\n  method: post\n  operationId: postApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api-keys\n  method: get\n  operationId: getApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/{id}\n  method: delete\n  operationId: deleteApiKeysById\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me/publish-tokens\n  method: post\n  operationId: postMePublishTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/publish-tokens\n  method: get\n  operationId:\
  \ getMePublishTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/publish-tokens/{id}\n  method: delete\n  operationId: deleteMePublishTokensById\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me/follows\n  method: get\n  operationId: getMeFollows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/follows\n  method: post\n  operationId: postMeFollows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/follows/{targetType}/{targetId}\n  method: delete\n  operationId: deleteMeFollowsByTargetTypeByTargetId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/feed\n  method: get\n  operationId: getMeFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/webhooks\n  method: get\n  operationId: getMeWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/webhooks\n  method: post\n  operationId: postMeWebhooks\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/webhooks/{id}\n  method: get\n  operationId: getMeWebhooksById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/webhooks/{id}\n  method: patch\n  operationId: patchMeWebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/webhooks/{id}\n  method: delete\n  operationId: deleteMeWebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/webhooks/{id}/rotate-secret\n  method: post\n  operationId: postMeWebhooksByIdRotateSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/webhooks/{id}/test\n  method: post\n  operationId: postMeWebhooksByIdTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/webhooks/{id}/deliveries\n \
  \ method: get\n  operationId: getMeWebhooksByIdDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/semantic-alerts\n  method: get\n  operationId: getMeSemanticAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/semantic-alerts\n  method: post\n  operationId: postMeSemanticAlerts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/semantic-alerts/{id}\n  method: get\n  operationId: getMeSemanticAlertsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /me/semantic-alerts/{id}\n  method: patch\n  operationId: patchMeSemanticAlertsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/semantic-alerts/{id}\n  method: delete\n  operationId: deleteMeSemanticAlertsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/workspaces\n  method: get\n  operationId: getMeWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/webhooks\n\
  \  method: get\n  operationId: getWorkspacesByWorkspaceIdWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/webhooks\n  method: post\n  operationId: postWorkspacesByWorkspaceIdWebhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/webhooks/{id}\n  method: get\n  operationId: getWorkspacesByWorkspaceIdWebhooksById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/webhooks/{id}\n  method: patch\n  operationId: patchWorkspacesByWorkspaceIdWebhooksById\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/webhooks/{id}\n  method: delete\n  operationId: deleteWorkspacesByWorkspaceIdWebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/webhooks/{id}/rotate-secret\n  method: post\n  operationId: postWorkspacesByWorkspaceIdWebhooksByIdRotateSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/webhooks/{id}/test\n  method: post\n  operationId: postWorkspacesByWorkspaceIdWebhooksByIdTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/webhooks/{id}/deliveries\n  method: get\n  operationId: getWorkspacesByWorkspaceIdWebhooksByIdDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /whats-changed\n  method: get\n  operationId: getWhatsChanged\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listing/capabilities\n\
  \  method: get\n  operationId: getListingCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listing/validate\n  method: post\n  operationId: postListingValidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listing/activate\n  method: post\n  operationId: postListingActivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listing/claim\n  method: post\n  operationId: postListingClaim\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listing/claim/verify\n  method: post\n  operationId: postListingClaimVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listing/claims\n  method: get\n  operationId: getListingClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listing/claims/{id}\n  method: delete\n  operationId: deleteListingClaimsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listing/promote\n  method: post\n  operationId: postListingPromote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/releases-sh/agentic-access/releases-sh-agentic-access.yml
summary_line: 94 operations · 31 acting · 3 human-in-the-loop
tags:
- Release Notes
- Index
- Open Data
- Automation
---
