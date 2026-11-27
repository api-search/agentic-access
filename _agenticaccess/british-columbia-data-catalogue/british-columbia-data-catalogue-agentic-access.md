---
acting_count: 0
action_class_counts:
  connected: 40
api_specs:
- filename: british-columbia-data-catalogue-tags-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Tags API
  slug: british-columbia-data-catalogue-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-tags-api-openapi.yml
- filename: british-columbia-data-catalogue-action-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Action API
  slug: british-columbia-data-catalogue-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-action-api-openapi.yml
- filename: british-columbia-data-catalogue-facebookposts-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Facebook Posts API
  slug: british-columbia-data-catalogue-facebookposts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-facebookposts-api-openapi.yml
- filename: british-columbia-data-catalogue-home-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Home API
  slug: british-columbia-data-catalogue-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-home-api-openapi.yml
- filename: british-columbia-data-catalogue-ministries-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Ministries API
  slug: british-columbia-data-catalogue-ministries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-ministries-api-openapi.yml
- filename: british-columbia-data-catalogue-newsletters-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Newsletters API
  slug: british-columbia-data-catalogue-newsletters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-newsletters-api-openapi.yml
- filename: british-columbia-data-catalogue-posts-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Posts API
  slug: british-columbia-data-catalogue-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-posts-api-openapi.yml
- filename: british-columbia-data-catalogue-sectors-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Sectors API
  slug: british-columbia-data-catalogue-sectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-sectors-api-openapi.yml
- filename: british-columbia-data-catalogue-services-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Services API
  slug: british-columbia-data-catalogue-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-services-api-openapi.yml
- filename: british-columbia-data-catalogue-slides-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Slides API
  slug: british-columbia-data-catalogue-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-slides-api-openapi.yml
- filename: british-columbia-data-catalogue-themes-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Themes API
  slug: british-columbia-data-catalogue-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-themes-api-openapi.yml
- filename: british-columbia-data-catalogue-resource-links-api-openapi.yml
  format: yaml
  label: British Columbia Data Catalogue Resource Links API
  slug: british-columbia-data-catalogue-resource-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/british-columbia-data-catalogue/openapi/british-columbia-data-catalogue-resource-links-api-openapi.yml
consequence_counts:
  read: 40
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: British Columbia Data Catalogue Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 40
overview: 'British Columbia Data Catalogue exposes 40 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 40 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: British Columbia Data Catalogue
provider_slug: british-columbia-data-catalogue
slug: british-columbia-data-catalogue-agentic-access
source_filename: british-columbia-data-catalogue-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/british-columbia-data-catalogue-action-api-openapi.yml, openapi/british-columbia-data-catalogue-facebookposts-api-openapi.yml,\n  openapi/british-columbia-data-catalogue-home-api-openapi.yml, openapi/british-columbia-data-catalogue-ministries-api-openapi.yml,\n  openapi/british-columbia-data-catalogue-newsletters-api-openapi.yml, openapi/british-columbia-data-catalogue-posts-api-openapi.yml,\n  openapi/british-columbia-data-catalogue-resource-links-api-openapi.yml, openapi/british-columbia-data-catalogue-sectors-api-openapi.yml,\n  openapi/british-columbia-data-catalogue-services-api-openapi.yml, openapi/british-columbia-data-catalogue-slides-api-openapi.yml,\n  openapi/british-columbia-data-catalogue-tags-api-openapi.yml, openapi/british-columbia-data-catalogue-themes-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting\
  \ point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    connected: 40\n  by_consequence:\n    read: 40\n  human_in_the_loop_required: 0\noperations:\n- path: /action/package_activity_list\n  method: get\n  operationId: getActionPackageActivityList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - admin:org\n    - admin:public_key\n    - admin:repo_hook\n    - delete_repo\n    - gist\n    - notifications\n    - public_repo\n    - read:org\n    - read:public_key\n    - read:repo_hook\n    - repo\n    - repo:status\n    - repo_deployment\n    - user\n    - user:email\n    - user:follow\n    - write:org\n    - write:public_key\n    - write:repo_hook\n- path: /action/package_activity_list_html\n  method: get\n  operationId: getActionPackageActivityListHtml\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - admin:org\n    - admin:public_key\n    - admin:repo_hook\n    - delete_repo\n    - gist\n    - notifications\n    - public_repo\n    - read:org\n    - read:public_key\n    - read:repo_hook\n    - repo\n    - repo:status\n    - repo_deployment\n    - user\n    - user:email\n    - user:follow\n    - write:org\n    - write:public_key\n    - write:repo_hook\n- path: /action/package_autocomplete\n  method: get\n  operationId: getActionPackageAutocomplete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - admin:org\n    - admin:public_key\n    - admin:repo_hook\n    - delete_repo\n    - gist\n    - notifications\n    - public_repo\n    - read:org\n    - read:public_key\n    - read:repo_hook\n    - repo\n    - repo:status\n\
  \    - repo_deployment\n    - user\n    - user:email\n    - user:follow\n    - write:org\n    - write:public_key\n    - write:repo_hook\n- path: /action/package_relationships_list\n  method: get\n  operationId: getActionPackageRelationshipsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - admin:org\n    - admin:public_key\n    - admin:repo_hook\n    - delete_repo\n    - gist\n    - notifications\n    - public_repo\n    - read:org\n    - read:public_key\n    - read:repo_hook\n    - repo\n    - repo:status\n    - repo_deployment\n    - user\n    - user:email\n    - user:follow\n    - write:org\n    - write:public_key\n    - write:repo_hook\n- path: /action/package_revision_list\n  method: get\n  operationId: getActionPackageRevisionList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n    scope:\n    - admin:org\n    - admin:public_key\n    - admin:repo_hook\n    - delete_repo\n    - gist\n    - notifications\n    - public_repo\n    - read:org\n    - read:public_key\n    - read:repo_hook\n    - repo\n    - repo:status\n    - repo_deployment\n    - user\n    - user:email\n    - user:follow\n    - write:org\n    - write:public_key\n    - write:repo_hook\n- path: /action/organization_activity_list\n  method: get\n  operationId: getActionOrganizationActivityList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - admin:org\n    - admin:public_key\n    - admin:repo_hook\n    - delete_repo\n    - gist\n    - notifications\n    - public_repo\n    - read:org\n    - read:public_key\n    - read:repo_hook\n    - repo\n    - repo:status\n    - repo_deployment\n    - user\n    - user:email\n    - user:follow\n    - write:org\n    - write:public_key\n    - write:repo_hook\n\
  - path: /action/organization_activity_list_html\n  method: get\n  operationId: getActionOrganizationActivityListHtml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - admin:org\n    - admin:public_key\n    - admin:repo_hook\n    - delete_repo\n    - gist\n    - notifications\n    - public_repo\n    - read:org\n    - read:public_key\n    - read:repo_hook\n    - repo\n    - repo:status\n    - repo_deployment\n    - user\n    - user:email\n    - user:follow\n    - write:org\n    - write:public_key\n    - write:repo_hook\n- path: /action/organization_follower_count\n  method: get\n  operationId: getActionOrganizationFollowerCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - admin:org\n    - admin:public_key\n    - admin:repo_hook\n    - delete_repo\n    - gist\n\
  \    - notifications\n    - public_repo\n    - read:org\n    - read:public_key\n    - read:repo_hook\n    - repo\n    - repo:status\n    - repo_deployment\n    - user\n    - user:email\n    - user:follow\n    - write:org\n    - write:public_key\n    - write:repo_hook\n- path: /action/organization_follower_list\n  method: get\n  operationId: getActionOrganizationFollowerList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - admin:org\n    - admin:public_key\n    - admin:repo_hook\n    - delete_repo\n    - gist\n    - notifications\n    - public_repo\n    - read:org\n    - read:public_key\n    - read:repo_hook\n    - repo\n    - repo:status\n    - repo_deployment\n    - user\n    - user:email\n    - user:follow\n    - write:org\n    - write:public_key\n    - write:repo_hook\n- path: /action/organization_list_for_user\n  method: get\n  operationId: getActionOrganizationListForUser\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - admin:org\n    - admin:public_key\n    - admin:repo_hook\n    - delete_repo\n    - gist\n    - notifications\n    - public_repo\n    - read:org\n    - read:public_key\n    - read:repo_hook\n    - repo\n    - repo:status\n    - repo_deployment\n    - user\n    - user:email\n    - user:follow\n    - write:org\n    - write:public_key\n    - write:repo_hook\n- path: /action/organization_revision_list\n  method: get\n  operationId: getActionOrganizationRevisionList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - admin:org\n    - admin:public_key\n    - admin:repo_hook\n    - delete_repo\n    - gist\n    - notifications\n    - public_repo\n    - read:org\n    - read:public_key\n    - read:repo_hook\n    - repo\n  \
  \  - repo:status\n    - repo_deployment\n    - user\n    - user:email\n    - user:follow\n    - write:org\n    - write:public_key\n    - write:repo_hook\n- path: /action/organization_autocomplete\n  method: get\n  operationId: getActionOrganizationAutocomplete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - admin:org\n    - admin:public_key\n    - admin:repo_hook\n    - delete_repo\n    - gist\n    - notifications\n    - public_repo\n    - read:org\n    - read:public_key\n    - read:repo_hook\n    - repo\n    - repo:status\n    - repo_deployment\n    - user\n    - user:email\n    - user:follow\n    - write:org\n    - write:public_key\n    - write:repo_hook\n- path: /action/related_list\n  method: get\n  operationId: getActionRelatedList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n    scope:\n    - admin:org\n    - admin:public_key\n    - admin:repo_hook\n    - delete_repo\n    - gist\n    - notifications\n    - public_repo\n    - read:org\n    - read:public_key\n    - read:repo_hook\n    - repo\n    - repo:status\n    - repo_deployment\n    - user\n    - user:email\n    - user:follow\n    - write:org\n    - write:public_key\n    - write:repo_hook\n- path: /api/FacebookPosts/ByUri\n  method: get\n  operationId: FacebookPosts_GetByUri\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Home\n  method: get\n  operationId: Home_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Ministries\n  method: get\n  operationId: Ministries_GetAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/Ministries/{key}\n  method: get\n  operationId: Ministries_GetOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Ministries/{key}/Minister\n  method: get\n  operationId: Ministries_GetMinister\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Newsletters\n  method: get\n  operationId: Newsletters_GetAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Newsletters/{newsletterKey}\n  method: get\n  operationId: Newsletters_GetOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Newsletters/{newsletterKey}/Editions/{editionKey}\n\
  \  method: get\n  operationId: Newsletters_GetEdition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Newsletters/{newsletterKey}/Editions/{editionKey}/Articles/{articleKey}\n  method: get\n  operationId: Newsletters_GetArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Newsletters/Images/{guid}\n  method: get\n  operationId: Newsletters_GetImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Posts/{key}\n  method: get\n  operationId: Posts_GetOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Posts\n  method: get\n  operationId: Posts_Get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Posts/Latest/{indexKind}/{indexKey}\n  method: get\n  operationId: Posts_GetLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Posts/Keys/{indexKind}/{indexKey}\n  method: get\n  operationId: Posts_GetAllKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Posts/Keys/{reference}\n  method: get\n  operationId: Posts_GetKeyFromReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Posts/LatestMediaUri/{mediaType}\n  method: get\n  operationId: Posts_GetLatestMediaUri\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ResourceLinks\n  method: get\n  operationId: ResourceLinks_GetAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Sectors\n  method: get\n  operationId: Sectors_GetAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Sectors/{key}\n  method: get\n  operationId: Sectors_GetOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Services\n  method: get\n  operationId: Services_GetAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Services/{key}\n\
  \  method: get\n  operationId: Services_GetOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Slides/{id}\n  method: get\n  operationId: Slides_GetOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Slides\n  method: get\n  operationId: Slides_GetAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Tags\n  method: get\n  operationId: Tags_GetAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Tags/{key}\n  method: get\n  operationId: Tags_GetOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/Themes\n  method: get\n  operationId: Themes_GetAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Themes/{key}\n  method: get\n  operationId: Themes_GetOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/british-columbia-data-catalogue/agentic-access/british-columbia-data-catalogue-agentic-access.yml
summary_line: 40 operations
tags:
- Open Data
- Government
- Canadian Government
- British Columbia
- Provincial Data
- CKAN
- Geospatial
- OGC
- WMS
- WFS
- Dataset Search
- Public Sector
---
