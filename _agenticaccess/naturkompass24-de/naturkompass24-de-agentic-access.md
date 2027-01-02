---
acting_count: 0
action_class_counts:
  connected: 23
api_specs:
- filename: naturkompass24-de-anderungen-api-openapi.yml
  format: yaml
  label: Naturkompass24 Änderungen API
  slug: naturkompass24-de-anderungen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-anderungen-api-openapi.yml
- filename: naturkompass24-de-arzneipflanzen-api-openapi.yml
  format: yaml
  label: Naturkompass24 Arzneipflanzen API
  slug: naturkompass24-de-arzneipflanzen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-arzneipflanzen-api-openapi.yml
- filename: naturkompass24-de-bonus-api-openapi.yml
  format: yaml
  label: Naturkompass24 Bonus API
  slug: naturkompass24-de-bonus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-bonus-api-openapi.yml
- filename: naturkompass24-de-erstattung-api-openapi.yml
  format: yaml
  label: Naturkompass24 Erstattung API
  slug: naturkompass24-de-erstattung-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-erstattung-api-openapi.yml
- filename: naturkompass24-de-evidenz-api-openapi.yml
  format: yaml
  label: Naturkompass24 Evidenz API
  slug: naturkompass24-de-evidenz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-evidenz-api-openapi.yml
- filename: naturkompass24-de-kassen-api-openapi.yml
  format: yaml
  label: Naturkompass24 Kassen API
  slug: naturkompass24-de-kassen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-kassen-api-openapi.yml
- filename: naturkompass24-de-quellen-api-openapi.yml
  format: yaml
  label: Naturkompass24 Quellen API
  slug: naturkompass24-de-quellen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-quellen-api-openapi.yml
- filename: naturkompass24-de-suche-und-antwort-api-openapi.yml
  format: yaml
  label: Naturkompass24 Suche und Antwort API
  slug: naturkompass24-de-suche-und-antwort-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-suche-und-antwort-api-openapi.yml
- filename: naturkompass24-de-verfahren-api-openapi.yml
  format: yaml
  label: Naturkompass24 Verfahren API
  slug: naturkompass24-de-verfahren-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-verfahren-api-openapi.yml
- filename: naturkompass24-de-verzeichnis-api-openapi.yml
  format: yaml
  label: Naturkompass24 Verzeichnis API
  slug: naturkompass24-de-verzeichnis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-verzeichnis-api-openapi.yml
- filename: naturkompass24-de-abzug-api-openapi.yml
  format: yaml
  label: Naturkompass24 Abzug API
  slug: naturkompass24-de-abzug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naturkompass24-de/openapi/naturkompass24-de-abzug-api-openapi.yml
consequence_counts:
  read: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Naturkompass24 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Naturkompass24 exposes 23 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Naturkompass24
provider_slug: naturkompass24-de
slug: naturkompass24-de-agentic-access
source_filename: naturkompass24-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: generated\nsource: openapi/naturkompass24-de-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 23\n  by_consequence:\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  operationId: verzeichnisLesen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kennzahlen\n  method: get\n  operationId: kennzahlenLesen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verfahren\n  method: get\n  operationId: verfahrenAuflisten\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verfahren/{schluessel}\n  method: get\n  operationId: verfahrenLesen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pflanzen\n  method: get\n  operationId: pflanzenAuflisten\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pflanze/{schluessel}\n  method: get\n  operationId: pflanzeLesen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kassen\n  method: get\n  operationId: kassenAuflisten\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/kasse/{schluessel}\n  method: get\n  operationId: kasseLesen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/erstattung\n  method: get\n  operationId: erstattungAuflisten\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/erstattung.csv\n  method: get\n  operationId: erstattungAlsTabelle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evidenz\n  method: get\n  operationId: evidenzAuflisten\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evidenz.csv\n  method: get\n  operationId: evidenzAlsTabelle\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bonus\n  method: get\n  operationId: bonusAuflisten\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bonus.csv\n  method: get\n  operationId: bonusAlsTabelle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quellen\n  method: get\n  operationId: quellenAuflisten\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quelle/{id}\n  method: get\n  operationId: quelleLesen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/aenderungen\n\
  \  method: get\n  operationId: aenderungenAuflisten\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/aenderung/{id}\n  method: get\n  operationId: aenderungLesen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/suche\n  method: get\n  operationId: suchen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/antwort\n  method: get\n  operationId: antwortLesen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/abzug\n  method: get\n  operationId: abzugLesen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/abzug.csv\n  method: get\n  operationId: abzugAlsTabelle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: openapiLesen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/naturkompass24-de/agentic-access/naturkompass24-de-agentic-access.yml
summary_line: 23 operations
tags:
- Company
- Health
- Insurance
- Germany
- Natural Medicine
---
