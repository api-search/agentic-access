---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 18
api_specs:
- filename: justblogged-com-api-keys-api-openapi.yml
  format: yaml
  label: JustBlogged API Keys API
  slug: justblogged-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-api-keys-api-openapi.yml
- filename: justblogged-com-blogs-api-openapi.yml
  format: yaml
  label: JustBlogged Blogs API
  slug: justblogged-com-blogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-blogs-api-openapi.yml
- filename: justblogged-com-collections-api-openapi.yml
  format: yaml
  label: JustBlogged Collections API
  slug: justblogged-com-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-collections-api-openapi.yml
- filename: justblogged-com-images-api-openapi.yml
  format: yaml
  label: JustBlogged Images API
  slug: justblogged-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-images-api-openapi.yml
- filename: justblogged-com-members-api-openapi.yml
  format: yaml
  label: JustBlogged Members API
  slug: justblogged-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-members-api-openapi.yml
- filename: justblogged-com-pages-api-openapi.yml
  format: yaml
  label: JustBlogged Pages API
  slug: justblogged-com-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-pages-api-openapi.yml
- filename: justblogged-com-posts-api-openapi.yml
  format: yaml
  label: JustBlogged Posts API
  slug: justblogged-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-posts-api-openapi.yml
- filename: justblogged-com-redirects-api-openapi.yml
  format: yaml
  label: JustBlogged Redirects API
  slug: justblogged-com-redirects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-redirects-api-openapi.yml
- filename: justblogged-com-tags-api-openapi.yml
  format: yaml
  label: JustBlogged Tags API
  slug: justblogged-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-tags-api-openapi.yml
- filename: justblogged-com-themes-api-openapi.yml
  format: yaml
  label: JustBlogged Themes API
  slug: justblogged-com-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-themes-api-openapi.yml
consequence_counts:
  read: 18
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: JustBlogged Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 45
overview: 'JustBlogged exposes 45 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 27 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: JustBlogged
provider_slug: justblogged-com
slug: justblogged-com-agentic-access
source_filename: justblogged-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/justblogged-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    acting: 27\n    connected: 18\n  by_consequence:\n    write: 27\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /upload-image\n  method: post\n  operationId: uploadImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs\n  method: get\n  operationId: listBlogs\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs\n  method: post\n  operationId: createBlog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}\n  method: get\n  operationId: getBlog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}\n  method: patch\n  operationId: updateBlog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}\n \
  \ method: delete\n  operationId: deleteBlog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/metadata\n  method: get\n  operationId: getBlogMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/metadata\n  method: patch\n  operationId: updateBlogMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/domain\n  method: patch\n  operationId: updateBlogDomain\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/theme\n  method: get\n  operationId: listThemeFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/theme/available\n  method: get\n  operationId: listAvailableThemes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/theme/settings\n  method: get\n  operationId: getThemeSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/theme/settings\n  method:\
  \ post\n  operationId: updateThemeSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/theme/switch\n  method: post\n  operationId: switchTheme\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/theme/files/{filePath}\n  method: get\n  operationId: getThemeFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/theme/files/{filePath}\n  method: put\n  operationId: updateThemeFile\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/theme/files/{filePath}\n  method: delete\n  operationId: deleteThemeFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/api-keys\n  method: get\n  operationId: listBlogApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/api-keys\n  method: post\n  operationId: createBlogApiKey\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/api-keys/{keyId}\n  method: delete\n  operationId: deleteBlogApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/members\n  method: get\n  operationId: listBlogMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/redirects\n  method: get\n  operationId: listRedirects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/redirects\n  method: post\n  operationId: createRedirect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/redirects/{redirectId}\n  method: get\n  operationId: getRedirect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/redirects/{redirectId}\n  method: patch\n  operationId: updateRedirect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /blogs/{blogId}/redirects/{redirectId}\n  method: delete\n  operationId: deleteRedirect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/posts\n  method: post\n  operationId: createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/posts/{postId}\n\
  \  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/posts/{postId}\n  method: patch\n  operationId: updatePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/posts/{postId}\n  method: delete\n  operationId: deletePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/pages\n  method: get\n  operationId: listPages\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/pages\n  method: post\n  operationId: createPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/pages/{pageId}\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/pages/{pageId}\n  method: patch\n  operationId: updatePage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/pages/{pageId}\n  method: delete\n  operationId: deletePage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/tags\n  method: get\n  operationId: listTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/tags\n  method: post\n  operationId: createTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/tags/{tagId}\n\
  \  method: patch\n  operationId: updateTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/tags/{tagId}\n  method: delete\n  operationId: deleteTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/collections\n  method: get\n  operationId: listCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/collections\n  method: post\n  operationId: createCollection\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/collections/{collectionId}\n  method: get\n  operationId: getCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogId}/collections/{collectionId}\n  method: patch\n  operationId: updateCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogId}/collections/{collectionId}\n  method: delete\n  operationId: deleteCollection\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/justblogged-com/agentic-access/justblogged-com-agentic-access.yml
summary_line: 45 operations · 27 acting
tags:
- Blogging
- Platform
- Free
- Custom-Domain
- Software-as-a-Service
---
