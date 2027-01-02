---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 16
api_specs:
- filename: naver-clova-api-openapi.yml
  format: yaml
  label: Naver Clova API
  slug: naver-clova-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-clova-api-openapi.yml
- filename: naver-maps-api-openapi.yml
  format: yaml
  label: Naver Maps API
  slug: naver-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-maps-api-openapi.yml
- filename: naver-naver-login-api-openapi.yml
  format: yaml
  label: Naver Naver Login API
  slug: naver-naver-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-naver-login-api-openapi.yml
- filename: naver-naver-services-api-openapi.yml
  format: yaml
  label: Naver Naver Services API
  slug: naver-naver-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-naver-services-api-openapi.yml
- filename: naver-papago-api-openapi.yml
  format: yaml
  label: Naver Papago API
  slug: naver-papago-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-papago-api-openapi.yml
consequence_counts:
  read: 16
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Naver Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'Naver exposes 25 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Naver
provider_slug: naver
slug: naver-agentic-access
source_filename: naver-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/naver-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    acting: 9\n    connected: 16\n  by_consequence:\n    write: 9\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/vision/face\n  method: post\n  operationId: vision.face\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vision/celebrity\n  method: post\n  operationId: vision.celebrity\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voice/tts.bin\n  method: post\n  operationId: voice.tts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datalab/search\n  method: post\n  operationId: search.datalab\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/{serviceid}\n  method: get\n  operationId: search.service\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/search/book_adv\n  method: get\n  operationId: search.book_adv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/local\n  method: get\n  operationId: search.local\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/movie\n  method: get\n  operationId: search.movie\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/util/shorturl\n  method: get\n  operationId: util.shorturl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/captcha/nkey\n  method: get\n  operationId: captcha.nkey\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/captcha/ncaptcha.bin\n  method: get\n  operationId: captcha.ncaptcha\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/captcha/skey\n  method: get\n  operationId: captcha.skey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/captcha/scaptcha\n  method: get\n  operationId: captcha.scaptcha\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/papago/n2mt\n  method: post\n  operationId: papago.nmt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/language/translate\n  method: post\n  operationId: papago.smt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/krdict/romanization\n  method: get\n  operationId: papago.romanization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/map/geocode\n  method: get\n  operationId: maps.geocode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/map/reversegeocode\n  method: get\n  operationId: maps.reversegeocode\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/map/staticmap.bin\n  method: get\n  operationId: maps.staticmap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nid/me\n  method: get\n  operationId: nid.me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog/writePost\n  method: post\n  operationId: blog.writePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blog/listCategory\n  method: get\n  operationId: blog.listCategory\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cafe/{clubid}/members\n  method: post\n  operationId: cafe.members\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cafe/{clubid}/menu/{menuid}/articles\n  method: post\n  operationId: cafe.articles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendar/createSchedule.json\n  method: post\n  operationId: calendar.createSchedule\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/naver/agentic-access/naver-agentic-access.yml
summary_line: 25 operations · 9 acting
tags:
- Search
- Translation
- Maps
- Cloud Platform
- Artificial Intelligence
- South Korea
- OAuth
- SMS
- OCR
- Webtoon
- Authentication
---
