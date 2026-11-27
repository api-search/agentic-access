---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: kvk-nl-abonnement-api-openapi.yml
  format: yaml
  label: Kamer van Koophandel (KVK) Abonnement API
  slug: kvk-nl-abonnement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvk-nl/openapi/kvk-nl-abonnement-api-openapi.yml
- filename: kvk-nl-basisprofiel-api-openapi.yml
  format: yaml
  label: Kamer van Koophandel (KVK) Basisprofiel API
  slug: kvk-nl-basisprofiel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvk-nl/openapi/kvk-nl-basisprofiel-api-openapi.yml
- filename: kvk-nl-naamgeving-api-openapi.yml
  format: yaml
  label: Kamer van Koophandel (KVK) Naamgeving API
  slug: kvk-nl-naamgeving-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvk-nl/openapi/kvk-nl-naamgeving-api-openapi.yml
- filename: kvk-nl-signaal-api-openapi.yml
  format: yaml
  label: Kamer van Koophandel (KVK) Signaal API
  slug: kvk-nl-signaal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvk-nl/openapi/kvk-nl-signaal-api-openapi.yml
- filename: kvk-nl-vestigingsprofiel-api-openapi.yml
  format: yaml
  label: Kamer van Koophandel (KVK) Vestigingsprofiel API
  slug: kvk-nl-vestigingsprofiel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvk-nl/openapi/kvk-nl-vestigingsprofiel-api-openapi.yml
- filename: kvk-nl-zoeken-api-openapi.yml
  format: yaml
  label: Kamer van Koophandel (KVK) Zoeken API
  slug: kvk-nl-zoeken-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kvk-nl/openapi/kvk-nl-zoeken-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kamer van Koophandel (KVK) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Kamer van Koophandel (KVK) exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kamer van Koophandel (KVK)
provider_slug: kvk-nl
slug: kvk-nl-agentic-access
source_filename: kvk-nl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/kvk-nl-basisprofiel-openapi.yml, openapi/kvk-nl-mutatieservice-openapi.yml,\n  openapi/kvk-nl-naamgeving-openapi.yml, openapi/kvk-nl-vestigingsprofiel-openapi.yml, openapi/kvk-nl-zoeken-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /basisprofielen/{kvkNummer}\n  method: get\n  operationId: getBasisprofielByKvkNummer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /basisprofielen/{kvkNummer}/eigenaar\n  method: get\n  operationId: getEigenaar\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /basisprofielen/{kvkNummer}/hoofdvestiging\n  method: get\n  operationId: getHoofdvestiging\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /basisprofielen/{kvkNummer}/vestigingen\n  method: get\n  operationId: getVestigingen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/abonnementen\n  method: get\n  operationId: listAbonnementen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/abonnementen/{abonnementId}\n  method: get\n  operationId: listSignalsByAbonnementId\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/abonnementen/{abonnementId}/signalen/{signaalId}\n  method: get\n  operationId: getSignalByAbonnementIdAndSignalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /naamgevingen/kvknummer/{kvkNummer}\n  method: get\n  operationId: naamgevingBijKvkNummer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vestigingsprofielen/{vestigingsnummer}\n  method: get\n  operationId: getVestigingByVestigingsnummer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zoeken\n  method: get\n  operationId: getResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kvk-nl/agentic-access/kvk-nl-agentic-access.yml
summary_line: 10 operations
tags:
- Company
- Business Register
- Government
- Netherlands
- Company Data
- KYC
- Open Data
---
