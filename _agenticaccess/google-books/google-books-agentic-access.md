---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 30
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
  read: 30
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Books Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 51
overview: 'Google Books exposes 51 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Books
provider_slug: google-books
slug: google-books-agentic-access
source_filename: google-books-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-books-bookshelves-api-openapi.yml, openapi/google-books-cloudloading-api-openapi.yml,\n  openapi/google-books-dictionary-api-openapi.yml, openapi/google-books-familysharing-api-openapi.yml,\n  openapi/google-books-layers-api-openapi.yml, openapi/google-books-myconfig-api-openapi.yml,\n  openapi/google-books-mylibrary-api-openapi.yml, openapi/google-books-notification-api-openapi.yml,\n  openapi/google-books-onboarding-api-openapi.yml, openapi/google-books-personalizedstream-api-openapi.yml,\n  openapi/google-books-promooffer-api-openapi.yml, openapi/google-books-series-api-openapi.yml,\n  openapi/google-books-volumes-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations:\
  \ 51\n  by_action_class:\n    connected: 30\n    acting: 21\n  by_consequence:\n    read: 30\n    write: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /books/v1/users/{userId}/bookshelves/{shelf}\n  method: get\n  operationId: books.bookshelves.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/users/{userId}/bookshelves\n  method: get\n  operationId: books.bookshelves.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/users/{userId}/bookshelves/{shelf}/volumes\n  method: get\n  operationId: books.bookshelves.volumes.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/cloudloading/addBook\n  method: post\n  operationId: books.cloudloading.addBook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/cloudloading/updateBook\n  method: post\n  operationId: books.cloudloading.updateBook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/cloudloading/deleteBook\n\
  \  method: post\n  operationId: books.cloudloading.deleteBook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/dictionary/listOfflineMetadata\n  method: get\n  operationId: books.dictionary.listOfflineMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/familysharing/unshare\n  method: post\n  operationId: books.familysharing.unshare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/familysharing/getFamilyInfo\n  method: get\n  operationId: books.familysharing.getFamilyInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/familysharing/share\n  method: post\n  operationId: books.familysharing.share\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/volumes/{volumeId}/layersummary/{summaryId}\n  method: get\n  operationId: books.layers.get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/volumes/{volumeId}/layersummary\n  method: get\n  operationId: books.layers.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/volumes/{volumeId}/layers/{layerId}/data\n  method: get\n  operationId: books.layers.annotationData.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/volumes/{volumeId}/layers/{layerId}/data/{annotationDataId}\n  method: get\n  operationId: books.layers.annotationData.get\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/volumes/{volumeId}/layers/{layerId}/annotations/{annotationId}\n  method: get\n  operationId: books.layers.volumeAnnotations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/volumes/{volumeId}/layers/{layerId}\n  method: get\n  operationId: books.layers.volumeAnnotations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/myconfig/releaseDownloadAccess\n  method: post\n  operationId: books.myconfig.releaseDownloadAccess\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/myconfig/syncVolumeLicenses\n  method: post\n  operationId: books.myconfig.syncVolumeLicenses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/myconfig/updateUserSettings\n  method: post\n  operationId: books.myconfig.updateUserSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/myconfig/getUserSettings\n  method: get\n  operationId: books.myconfig.getUserSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/myconfig/requestAccess\n  method: post\n  operationId: books.myconfig.requestAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/mylibrary/annotations\n  method: get\n  operationId:\
  \ books.mylibrary.annotations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/mylibrary/annotations\n  method: post\n  operationId: books.mylibrary.annotations.insert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/mylibrary/annotations/summary\n  method: post\n  operationId: books.mylibrary.annotations.summary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/mylibrary/annotations/{annotationId}\n  method: delete\n  operationId: books.mylibrary.annotations.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/mylibrary/annotations/{annotationId}\n  method: put\n  operationId: books.mylibrary.annotations.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /books/v1/mylibrary/bookshelves/{shelf}/moveVolume\n  method: post\n  operationId: books.mylibrary.bookshelves.moveVolume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/mylibrary/bookshelves/{shelf}/clearVolumes\n  method: post\n  operationId: books.mylibrary.bookshelves.clearVolumes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/mylibrary/bookshelves\n\
  \  method: get\n  operationId: books.mylibrary.bookshelves.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/mylibrary/bookshelves/{shelf}\n  method: get\n  operationId: books.mylibrary.bookshelves.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/mylibrary/bookshelves/{shelf}/removeVolume\n  method: post\n  operationId: books.mylibrary.bookshelves.removeVolume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /books/v1/mylibrary/bookshelves/{shelf}/addVolume\n  method: post\n  operationId: books.mylibrary.bookshelves.addVolume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/mylibrary/bookshelves/{shelf}/volumes\n  method: get\n  operationId: books.mylibrary.bookshelves.volumes.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/mylibrary/readingpositions/{volumeId}/setPosition\n  method: post\n  operationId: books.mylibrary.readingpositions.setPosition\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/mylibrary/readingpositions/{volumeId}\n  method: get\n  operationId: books.mylibrary.readingpositions.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/notification/get\n  method: get\n  operationId: books.notification.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/onboarding/listCategories\n  method: get\n  operationId:\
  \ books.onboarding.listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/onboarding/listCategoryVolumes\n  method: get\n  operationId: books.onboarding.listCategoryVolumes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/personalizedstream/get\n  method: get\n  operationId: books.personalizedstream.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/promooffer/dismiss\n  method: post\n  operationId: books.promooffer.dismiss\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/promooffer/accept\n  method: post\n  operationId: books.promooffer.accept\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/promooffer/get\n  method: get\n  operationId: books.promooffer.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /books/v1/series/get\n  method: get\n  operationId: books.series.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/series/membership/get\n  method: get\n  operationId: books.series.membership.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/volumes\n  method: get\n  operationId: books.volumes.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/volumes/{volumeId}\n  method: get\n  operationId: books.volumes.get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/volumes/useruploaded\n  method: get\n  operationId: books.volumes.useruploaded.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/volumes/recommended/rate\n  method: post\n  operationId: books.volumes.recommended.rate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/books\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /books/v1/volumes/recommended\n  method: get\n  operationId: books.volumes.recommended.list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/volumes/{volumeId}/associated\n  method: get\n  operationId: books.volumes.associated.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/v1/volumes/mybooks\n  method: get\n  operationId: books.volumes.mybooks.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/books\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/google-books/agentic-access/google-books-agentic-access.yml
summary_line: 51 operations · 21 acting
tags:
- Books
- Ebooks
- Google
- Library
- Publishing
- Reading
- Search
---
