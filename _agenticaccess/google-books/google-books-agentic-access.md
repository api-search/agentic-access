---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 6
api_specs:
- filename: google-books-volumes-api-openapi.yml
  format: yaml
  label: Google Books Volumes API
  slug: google-books-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-books/openapi/google-books-volumes-api-openapi.yml
- filename: google-books-bookshelves-api-openapi.yml
  format: yaml
  label: Google Books Bookshelves API
  slug: google-books-bookshelves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-books/openapi/google-books-bookshelves-api-openapi.yml
- filename: google-books-cloudloading-api-openapi.yml
  format: yaml
  label: Google Books Cloudloading API
  slug: google-books-cloudloading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-books/openapi/google-books-cloudloading-api-openapi.yml
- filename: google-books-dictionary-api-openapi.yml
  format: yaml
  label: Google Books Dictionary API
  slug: google-books-dictionary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-books/openapi/google-books-dictionary-api-openapi.yml
- filename: google-books-familysharing-api-openapi.yml
  format: yaml
  label: Google Books Familysharing API
  slug: google-books-familysharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-books/openapi/google-books-familysharing-api-openapi.yml
- filename: google-books-layers-api-openapi.yml
  format: yaml
  label: Google Books Layers API
  slug: google-books-layers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-books/openapi/google-books-layers-api-openapi.yml
- filename: google-books-myconfig-api-openapi.yml
  format: yaml
  label: Google Books Myconfig API
  slug: google-books-myconfig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-books/openapi/google-books-myconfig-api-openapi.yml
- filename: google-books-notification-api-openapi.yml
  format: yaml
  label: Google Books Notification API
  slug: google-books-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-books/openapi/google-books-notification-api-openapi.yml
- filename: google-books-onboarding-api-openapi.yml
  format: yaml
  label: Google Books Onboarding API
  slug: google-books-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-books/openapi/google-books-onboarding-api-openapi.yml
- filename: google-books-personalizedstream-api-openapi.yml
  format: yaml
  label: Google Books Personalizedstream API
  slug: google-books-personalizedstream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-books/openapi/google-books-personalizedstream-api-openapi.yml
- filename: google-books-promooffer-api-openapi.yml
  format: yaml
  label: Google Books Promooffer API
  slug: google-books-promooffer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-books/openapi/google-books-promooffer-api-openapi.yml
- filename: google-books-series-api-openapi.yml
  format: yaml
  label: Google Books Series API
  slug: google-books-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-books/openapi/google-books-series-api-openapi.yml
- filename: google-books-mylibrary-api-openapi.yml
  format: yaml
  label: Google Books Books Mylibrary API
  slug: google-books-mylibrary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-books/openapi/google-books-mylibrary-api-openapi.yml
consequence_counts:
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Books Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Google Books exposes 8 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Books
provider_slug: google-books
slug: google-books-agentic-access
source_filename: google-books-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/books.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 6\n    acting: 2\n  by_consequence:\n    read: 6\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /volumes\n  method: get\n  operationId: listVolumes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /volumes/{volumeId}\n  method: get\n  operationId: getVolume\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}/bookshelves\n  method: get\n  operationId:\
  \ listBookshelves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}/bookshelves/{shelf}\n  method: get\n  operationId: getBookshelf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}/bookshelves/{shelf}/volumes\n  method: get\n  operationId: listBookshelfVolumes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mylibrary/bookshelves\n  method: get\n  operationId: listMyBookshelves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mylibrary/bookshelves/{shelf}/addVolume\n  method: post\n  operationId: addVolumeToBookshelf\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mylibrary/bookshelves/{shelf}/removeVolume\n  method: post\n  operationId: removeVolumeFromBookshelf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/google-books/agentic-access/google-books-agentic-access.yml
summary_line: 8 operations · 2 acting
tags:
- Books
- Ebooks
- Google
- Library
- Publishing
- Reading
- Search
---
