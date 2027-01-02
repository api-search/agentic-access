---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 17
api_specs:
- filename: google-blogger-blogs-api-openapi.yml
  format: yaml
  label: Google Blogger Blogs API
  slug: google-blogger-blogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-blogs-api-openapi.yml
- filename: google-blogger-users-api-openapi.yml
  format: yaml
  label: Google Blogger Users API
  slug: google-blogger-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-users-api-openapi.yml
- filename: google-blogger-comments-api-openapi.yml
  format: yaml
  label: Google Blogger Comments API
  slug: google-blogger-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-comments-api-openapi.yml
- filename: google-blogger-pages-api-openapi.yml
  format: yaml
  label: Google Blogger Pages API
  slug: google-blogger-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-pages-api-openapi.yml
- filename: google-blogger-posts-api-openapi.yml
  format: yaml
  label: Google Blogger Posts API
  slug: google-blogger-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-posts-api-openapi.yml
- filename: google-blogger-blog-user-infos-api-openapi.yml
  format: yaml
  label: Google Blogger Blogger Blog User Infos API
  slug: google-blogger-blog-user-infos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-blog-user-infos-api-openapi.yml
- filename: google-blogger-page-views-api-openapi.yml
  format: yaml
  label: Google Blogger Blogger Page Views API
  slug: google-blogger-page-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-page-views-api-openapi.yml
- filename: google-blogger-post-user-infos-api-openapi.yml
  format: yaml
  label: Google Blogger Blogger Post User Infos API
  slug: google-blogger-post-user-infos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-post-user-infos-api-openapi.yml
consequence_counts:
  read: 17
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Blogger Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'Google Blogger exposes 33 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Blogger
provider_slug: google-blogger
slug: google-blogger-agentic-access
source_filename: google-blogger-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-blogger-blog-user-infos-api-openapi.yml, openapi/google-blogger-blogs-api-openapi.yml,\n  openapi/google-blogger-comments-api-openapi.yml, openapi/google-blogger-page-views-api-openapi.yml,\n  openapi/google-blogger-pages-api-openapi.yml, openapi/google-blogger-post-user-infos-api-openapi.yml,\n  openapi/google-blogger-posts-api-openapi.yml, openapi/google-blogger-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 17\n    acting: 16\n  by_consequence:\n    read: 17\n    write: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /v3/users/{userId}/blogs/{blogId}\n  method: get\n  operationId: blogger.blogUserInfos.get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/blogs/byurl\n  method: get\n  operationId: blogger.blogs.getByUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/blogs/{blogId}\n  method: get\n  operationId: blogger.blogs.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/users/{userId}/blogs\n  method: get\n  operationId:\
  \ blogger.blogs.listByUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/blogs/{blogId}/posts/{postId}/comments/{commentId}/approve\n  method: post\n  operationId: blogger.comments.approve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/comments\n  method: get\n  operationId: blogger.comments.listByBlog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n\
  \    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/blogs/{blogId}/posts/{postId}/comments\n  method: get\n  operationId: blogger.comments.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/blogs/{blogId}/posts/{postId}/comments/{commentId}/removecontent\n  method: post\n  operationId: blogger.comments.removeContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/posts/{postId}/comments/{commentId}/spam\n\
  \  method: post\n  operationId: blogger.comments.markAsSpam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/posts/{postId}/comments/{commentId}\n  method: get\n  operationId: blogger.comments.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/blogs/{blogId}/posts/{postId}/comments/{commentId}\n  method: delete\n  operationId: blogger.comments.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/pageviews\n  method: get\n  operationId: blogger.pageViews.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/blogs/{blogId}/pages/{pageId}\n  method: patch\n  operationId: blogger.pages.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/pages/{pageId}\n\
  \  method: delete\n  operationId: blogger.pages.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/pages/{pageId}\n  method: put\n  operationId: blogger.pages.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/pages/{pageId}\n  method: get\n  operationId: blogger.pages.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/blogs/{blogId}/pages/{pageId}/revert\n  method: post\n  operationId: blogger.pages.revert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/pages\n  method: get\n  operationId: blogger.pages.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/blogs/{blogId}/pages\n  method:\
  \ post\n  operationId: blogger.pages.insert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/pages/{pageId}/publish\n  method: post\n  operationId: blogger.pages.publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/users/{userId}/blogs/{blogId}/posts/{postId}\n  method: get\n  operationId: blogger.postUserInfos.get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/users/{userId}/blogs/{blogId}/posts\n  method: get\n  operationId: blogger.postUserInfos.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/blogs/{blogId}/posts/{postId}/publish\n  method: post\n  operationId: blogger.posts.publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v3/blogs/{blogId}/posts/{postId}\n  method: delete\n  operationId: blogger.posts.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/posts/{postId}\n  method: get\n  operationId: blogger.posts.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/blogs/{blogId}/posts/{postId}\n  method: put\n  operationId: blogger.posts.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/posts/{postId}\n  method: patch\n  operationId: blogger.posts.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/posts/{postId}/revert\n  method: post\n  operationId: blogger.posts.revert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/posts/search\n  method: get\n  operationId: blogger.posts.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/blogs/{blogId}/posts/bypath\n  method: get\n  operationId: blogger.posts.getByPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/blogs/{blogId}/posts\n  method: post\n  operationId: blogger.posts.insert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/blogger\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/blogs/{blogId}/posts\n  method: get\n  operationId: blogger.posts.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/users/{userId}\n  method: get\n  operationId: blogger.users.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/blogger\n    - https://www.googleapis.com/auth/blogger.readonly\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/google-blogger/agentic-access/google-blogger-agentic-access.yml
summary_line: 33 operations · 16 acting
tags:
- Blogging
- CMS
- Comments
- Google
- Pages
- Posts
- Publishing
---
