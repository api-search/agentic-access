---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 26
api_specs:
- filename: zoomin-announcements-api-openapi.yml
  format: yaml
  label: Zoomin Announcements API
  slug: zoomin-announcements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-announcements-api-openapi.yml
- filename: zoomin-audit-api-openapi.yml
  format: yaml
  label: Zoomin Audit API
  slug: zoomin-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-audit-api-openapi.yml
- filename: zoomin-bundle-api-openapi.yml
  format: yaml
  label: Zoomin Bundle API
  slug: zoomin-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-bundle-api-openapi.yml
- filename: zoomin-bundle-list-api-openapi.yml
  format: yaml
  label: Zoomin Bundle List API
  slug: zoomin-bundle-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-bundle-list-api-openapi.yml
- filename: zoomin-categories-api-openapi.yml
  format: yaml
  label: Zoomin Categories API
  slug: zoomin-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-categories-api-openapi.yml
- filename: zoomin-content-role-group-api-openapi.yml
  format: yaml
  label: Zoomin Content Role Group API
  slug: zoomin-content-role-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-content-role-group-api-openapi.yml
- filename: zoomin-ratings-comments-votes-api-openapi.yml
  format: yaml
  label: Zoomin Ratings, comments, votes API
  slug: zoomin-ratings-comments-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-ratings-comments-votes-api-openapi.yml
- filename: zoomin-search-api-openapi.yml
  format: yaml
  label: Zoomin Search API
  slug: zoomin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-search-api-openapi.yml
- filename: zoomin-system-api-openapi.yml
  format: yaml
  label: Zoomin System API
  slug: zoomin-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-system-api-openapi.yml
- filename: zoomin-taxonomy-api-openapi.yml
  format: yaml
  label: Zoomin Taxonomy API
  slug: zoomin-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-taxonomy-api-openapi.yml
- filename: zoomin-users-api-openapi.yml
  format: yaml
  label: Zoomin Users API
  slug: zoomin-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-users-api-openapi.yml
consequence_counts:
  read: 26
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Zoomin Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 43
overview: 'Zoomin exposes 43 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zoomin
provider_slug: zoomin
slug: zoomin-agentic-access
source_filename: zoomin-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/zoomin-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    connected: 26\n    acting: 17\n  by_consequence:\n    read: 26\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /api/admin/announcement\n  method: get\n  operationId: GET_admin-announcement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/audit\n  method: get\n  operationId: GET_audit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/audit/actions\n  method:\
  \ get\n  operationId: GET_audit-actions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bundlelist\n  method: get\n  operationId: GET_bundlelist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bundlelist\n  method: post\n  operationId: POST_bundlelist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bundle/{bundle-id}/archivestatus/{boolean}\n  method: post\n  operationId: POST_bundle-bundle-id-archivestatus-boolean\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/bundle/{bundle-id}/pages\n  method: get\n  operationId: GET_bundle-bundleid-pages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bundle/{bundle-id}/toc\n  method: get\n  operationId: GET_bundle-bundleid-toc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bundle/{bundle-id}\n  method: get\n  operationId: GET_bundle-bundleid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bundle/{bundle-id}\n  method: delete\n  operationId: DELETE_bundle-bundleid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bundle/{bundle-id}/page/{nav-path}\n  method: get\n  operationId: GET_bundle-bundleid-page-navpath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bundle/{bundle-id}/resource/{nav-path}\n  method: get\n  operationId: GET_bundle-bundleid-resource-navpath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bundle/{bundle-id}/raw/resource/{language}/{nav-path}\n  method: get\n  operationId: GET_bundle-bundleid-raw-resource-language-navpath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bundle/{bundle-id}/delete/pdf/{language}\n  method:\
  \ delete\n  operationId: DELETE_api-bundle-SlugSheaf-delete-pdf-Language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bundle/{bundle-id}/zip/{language}\n  method: get\n  operationId: GET_bundle-bundleid-zip-language\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/categories\n  method: get\n  operationId: GET_categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/categories\n  method: put\n  operationId: PUT_categories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/localcategories/{language}\n  method: get\n  operationId: GET_api-localcategories-language\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/localcategories/{language}\n  method: put\n  operationId: PUT_api-localcategories-language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/users/{user-id}\n  method: get\n  operationId: GET_users-user-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/users/{user-id}\n  method: put\n  operationId: PUT_users-user-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/users\n  method: get\n  operationId: GET_users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/users\n  method: post\n  operationId: POST_users\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/user/delete/{user-id}\n  method: delete\n  operationId: DELETE_user-delete-user-id\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/user\n  method: get\n  operationId: GET_user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/comments/page/{page-id}\n  method: get\n  operationId: GET_comments-page-page-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/comments/page/{page-id}\n  method: post\n  operationId: POST_comments-page-page-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/comments\n  method: get\n  operationId: GET_comments-href\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/comments\n  method: post\n  operationId: POST_comments-href\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/comments/{comment-id}\n  method: put\n  operationId: PUT_comments-comment-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/comments/{comment-id}\n  method: delete\n  operationId: DELETE_comments-comments-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/version\n  method: get\n  operationId: GET_version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/taxonomy\n  method: get\n  operationId: GET_taxonomy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/taxonomy\n  method: put\n  operationId: PUT_taxonomy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/localtaxonomy/{language}\n  method: get\n  operationId: GET_api-localtaxonomy-language\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/localtaxonomy/{language}\n  method: put\n  operationId: PUT_api-localtaxonomy-language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/contentrolegroups\n  method: get\n  operationId: GET_contentrolegroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/contentrolegroups\n  method: post\n  operationId: POST_contentrolegroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/contentrolegroup/{crg-id}\n  method: get\n  operationId: GET_contentrolegroup-crg-ig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contentrolegroup/{crg-id}\n  method: put\n  operationId: PUT_contentrolegroup-crgId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/contentrolegroup/{crg-id}\n  method: delete\n  operationId: DELETE_contentrolegroup-crg-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search\n  method: get\n  operationId: GET_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search\n  method: post\n  operationId: POST_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/zoomin/agentic-access/zoomin-agentic-access.yml
summary_line: 43 operations · 17 acting
tags:
- Company
- Cloud
- Content
- Documentation
- Knowledge Management
- Customer Service
- Customer Experience
- Analytics
- Salesforce
---
