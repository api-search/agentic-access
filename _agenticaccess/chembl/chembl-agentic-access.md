---
acting_count: 0
action_class_counts:
  connected: 13
api_specs:
- filename: chembl-activities-api-openapi.yml
  format: yaml
  label: ChEMBL Activities API
  slug: chembl-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chembl/openapi/chembl-activities-api-openapi.yml
- filename: chembl-assays-api-openapi.yml
  format: yaml
  label: ChEMBL Assays API
  slug: chembl-assays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chembl/openapi/chembl-assays-api-openapi.yml
- filename: chembl-drugs-api-openapi.yml
  format: yaml
  label: ChEMBL Drugs API
  slug: chembl-drugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chembl/openapi/chembl-drugs-api-openapi.yml
- filename: chembl-efo-disease-terms-api-openapi.yml
  format: yaml
  label: ChEMBL EFO disease terms API
  slug: chembl-efo-disease-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chembl/openapi/chembl-efo-disease-terms-api-openapi.yml
- filename: chembl-hpo-api-openapi.yml
  format: yaml
  label: ChEMBL HPO API
  slug: chembl-hpo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chembl/openapi/chembl-hpo-api-openapi.yml
- filename: chembl-intact-api-openapi.yml
  format: yaml
  label: ChEMBL Intact API
  slug: chembl-intact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chembl/openapi/chembl-intact-api-openapi.yml
- filename: chembl-molecules-api-openapi.yml
  format: yaml
  label: ChEMBL Molecules API
  slug: chembl-molecules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chembl/openapi/chembl-molecules-api-openapi.yml
- filename: chembl-proteins-api-openapi.yml
  format: yaml
  label: ChEMBL Proteins API
  slug: chembl-proteins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chembl/openapi/chembl-proteins-api-openapi.yml
- filename: chembl-pubchem-bioassay-sids-api-openapi.yml
  format: yaml
  label: ChEMBL PubChem Bioassay Sids API
  slug: chembl-pubchem-bioassay-sids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chembl/openapi/chembl-pubchem-bioassay-sids-api-openapi.yml
- filename: chembl-pubchem-biossays-api-openapi.yml
  format: yaml
  label: ChEMBL PubChem Biossays API
  slug: chembl-pubchem-biossays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chembl/openapi/chembl-pubchem-biossays-api-openapi.yml
- filename: chembl-pubchem-compounds-api-openapi.yml
  format: yaml
  label: ChEMBL PubChem Compounds API
  slug: chembl-pubchem-compounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chembl/openapi/chembl-pubchem-compounds-api-openapi.yml
- filename: chembl-pubchem-substances-api-openapi.yml
  format: yaml
  label: ChEMBL PubChem Substances API
  slug: chembl-pubchem-substances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chembl/openapi/chembl-pubchem-substances-api-openapi.yml
- filename: chembl-targets-api-openapi.yml
  format: yaml
  label: ChEMBL Targets API
  slug: chembl-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chembl/openapi/chembl-targets-api-openapi.yml
consequence_counts:
  read: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ChEMBL Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'ChEMBL exposes 13 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ChEMBL
provider_slug: chembl
slug: chembl-agentic-access
source_filename: chembl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/chembl-activities-api-openapi.yml, openapi/chembl-assays-api-openapi.yml, openapi/chembl-drugs-api-openapi.yml,\n  openapi/chembl-efo-disease-terms-api-openapi.yml, openapi/chembl-hpo-api-openapi.yml, openapi/chembl-intact-api-openapi.yml,\n  openapi/chembl-molecules-api-openapi.yml, openapi/chembl-proteins-api-openapi.yml, openapi/chembl-pubchem-bioassay-sids-api-openapi.yml,\n  openapi/chembl-pubchem-biossays-api-openapi.yml, openapi/chembl-pubchem-compounds-api-openapi.yml,\n  openapi/chembl-pubchem-substances-api-openapi.yml, openapi/chembl-targets-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 13\n  by_consequence:\n    read:\
  \ 13\n  human_in_the_loop_required: 0\noperations:\n- path: /activities\n  method: get\n  operationId: getActivitiesUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assays\n  method: get\n  operationId: getAssaysUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drugs\n  method: get\n  operationId: getDrugsUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /efo\n  method: get\n  operationId: getEFOUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hpo\n  method: get\n  operationId: getHpoUsingGET\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intact\n  method: get\n  operationId: getIntactUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /molecules\n  method: get\n  operationId: getMoleculesUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proteins\n  method: get\n  operationId: getProteinsUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pubchem/bioassays/sids\n  method: get\n  operationId: getBioassaysUsingGET_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pubchem/bioassays\n\
  \  method: get\n  operationId: getBioassaysUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pubchem/compounds\n  method: get\n  operationId: getCompoundsUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pubchem/substances\n  method: get\n  operationId: getSubstancesUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /targets\n  method: get\n  operationId: getTargetsUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/chembl/agentic-access/chembl-agentic-access.yml
summary_line: 13 operations
tags:
- Drug Discovery
- Bioactivity
- Molecules
- Cheminformatics
- Life Sciences
- Bioinformatics
- Pharmacology
- EMBL-EBI
---
