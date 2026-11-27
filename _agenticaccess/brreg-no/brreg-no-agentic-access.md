---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 48
api_specs:
- filename: brreg-no-enheter-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Enheter API
  slug: brreg-no-enheter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-enheter-api-openapi.yml
- filename: brreg-no-frivillighetsregisteret-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Frivillighetsregisteret API
  slug: brreg-no-frivillighetsregisteret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-frivillighetsregisteret-api-openapi.yml
- filename: brreg-no-generelt-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Generelt API
  slug: brreg-no-generelt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-generelt-api-openapi.yml
- filename: brreg-no-kommuner-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Kommuner API
  slug: brreg-no-kommuner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-kommuner-api-openapi.yml
- filename: brreg-no-kopi-av-rsregnskap-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Kopi av årsregnskap API
  slug: brreg-no-kopi-av-rsregnskap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-kopi-av-rsregnskap-api-openapi.yml
- filename: brreg-no-matrikkelenheter-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Matrikkelenheter API
  slug: brreg-no-matrikkelenheter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-matrikkelenheter-api-openapi.yml
- filename: brreg-no-mellombalanse-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Mellombalanse API
  slug: brreg-no-mellombalanse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-mellombalanse-api-openapi.yml
- filename: brreg-no-oppdateringer-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Oppdateringer API
  slug: brreg-no-oppdateringer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-oppdateringer-api-openapi.yml
- filename: brreg-no-organisasjonsformer-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Organisasjonsformer API
  slug: brreg-no-organisasjonsformer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-organisasjonsformer-api-openapi.yml
- filename: brreg-no-partiregisteret-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Partiregisteret API
  slug: brreg-no-partiregisteret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-partiregisteret-api-openapi.yml
- filename: brreg-no-regnskapsregisteret-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Regnskapsregisteret API
  slug: brreg-no-regnskapsregisteret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-regnskapsregisteret-api-openapi.yml
- filename: brreg-no-roller-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Roller API
  slug: brreg-no-roller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-roller-api-openapi.yml
- filename: brreg-no-statistikk-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Statistikk API
  slug: brreg-no-statistikk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-statistikk-api-openapi.yml
- filename: brreg-no-underenheter-api-openapi.yml
  format: yaml
  label: Brønnøysundregistrene Underenheter API
  slug: brreg-no-underenheter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brreg-no/openapi/brreg-no-underenheter-api-openapi.yml
consequence_counts:
  read: 48
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Brønnøysundregistrene Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 49
overview: 'Brønnøysundregistrene exposes 49 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 48 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Brønnøysundregistrene
provider_slug: brreg-no
slug: brreg-no-agentic-access
source_filename: brreg-no-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/brreg-no-enhetsregisteret-openapi.yml, openapi/brreg-no-regnskapsregisteret-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    connected: 48\n    acting: 1\n  by_consequence:\n    read: 48\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /partiregisteret/api/lastned/csv\n  method: get\n  operationId: lastnedPartiregisteretCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api\n  method: get\n  operationId: hentTjenester\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/enheter\n  method: get\n  operationId: hentEnheter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/enheter/lastned\n  method: get\n  operationId: lastnedEnheter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/enheter/lastned/csv\n  method: get\n  operationId: lastnedEnheterCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/enheter/lastned/regneark\n  method: get\n  operationId: lastnedEnheterRegneark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /enhetsregisteret/api/enheter/{enhetorgnr}\n  method: get\n  operationId: hentEnhet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/enheter/{enhetorgnr}/roller\n  method: get\n  operationId: hentRoller\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/konsernstruktur/{enhetorgnr}\n  method: get\n  operationId: hentKonsernstruktur\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/konsernstruktur/{enhetorgnr}/csv\n  method: get\n  operationId: hentKonsernstrukturCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/autorisert-api/enheter/{enhetorgnr}/roller\n  method: get\n  operationId: hentRollerMedFnr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/underenheter\n  method: get\n  operationId: hentUnderenheter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/underenheter/lastned\n  method: get\n  operationId: lastnedUnderenheter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/underenheter/lastned/csv\n  method: get\n  operationId: lastnedUnderenheterCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/underenheter/lastned/regneark\n  method: get\n  operationId: lastnedUnderenheterRegneark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/underenheter/{underenhetorgnr}\n  method: get\n  operationId: hentUnderenhet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/kommuner\n  method: get\n  operationId: hentKommuner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/kommuner/{kommunenr}\n  method: get\n  operationId: hentKommune\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /enhetsregisteret/api/organisasjonsformer\n  method: get\n  operationId: hentOrganisasjonsformer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/organisasjonsformer/enheter\n  method: get\n  operationId: hentOrganisasjonsformerForEnheter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/organisasjonsformer/underenheter\n  method: get\n  operationId: hentOrganisasjonsformerForUnderenheter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/organisasjonsformer/{organisasjonskode}\n  method: get\n  operationId: hentOrganisasjonsform\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/matrikkelenhet\n  method: get\n  operationId: hentMatrikkelenheter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/oppdateringer/roller\n  method: get\n  operationId: hentOppdateringerForRoller\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/oppdateringer/enheter\n  method: get\n  operationId: hentOppdateringerForEnheter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/oppdateringer/underenheter\n  method: get\n  operationId: hentOppdateringerForUnderenheter\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/roller/totalbestand\n  method: get\n  operationId: lastnedRollerTotalbestand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/autorisert-api/roller/totalbestand\n  method: get\n  operationId: lastnedRollerTotalbestandMedPid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/autorisert-api/personer/rolleutskrift\n  method: post\n  operationId: hentRolleutskriftForPerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /enhetsregisteret/api/roller/representanter\n  method: get\n  operationId: hentRolleRepresentanter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/roller/rollegruppetyper\n  method: get\n  operationId: hentRollegruppetyper\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/roller/rolletyper\n  method: get\n  operationId: hentRolletyper\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enhetsregisteret/api/roller/enheter/{enhetorgnr}/juridiskeroller\n  method: get\n  operationId: hentJuridiskeRoller\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /frivillighetsregisteret/api/frivillige-organisasjoner\n  method: get\n  operationId: sokFrivilligeOrganisasjoner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /frivillighetsregisteret/api/frivillige-organisasjoner/{organisasjonsnummer}\n  method: get\n  operationId: hentFrivilligOrganisasjon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /frivillighetsregisteret/api/frivillige-organisasjoner/totalbestand/csv\n  method: get\n  operationId: frivilligeOrganisasjonerTotalbestandCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /frivillighetsregisteret/api/icnpo-kategorier\n  method: get\n\
  \  operationId: hentIcnpoKategorier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /frivillighetsregisteret/api/informasjonstyper\n  method: get\n  operationId: hentInformasjonstyperIFrivillighetsregisteret\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statistikk/by-orgnr\n  method: get\n  operationId: getStatisticsByOrgnr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statistikk/by-method\n  method: get\n  operationId: getStatisticsByMethod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statistikk/by-ip\n  method: get\n  operationId: getStatisticsByIp\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regnskapsregisteret/regnskap/{orgNummer}\n  method: get\n  operationId: getRegnskap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regnskapsregisteret/regnskap/{orgNummer}/{id}\n  method: get\n  operationId: getRegnskapById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regnskapsregisteret/regnskap/{orgNummer}/csv\n  method: get\n  operationId: getRegnskapCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regnskapsregisteret/regnskap/log\n  method: get\n  operationId: getLog\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regnskapsregisteret/regnskap/aarsregnskap/mellombalanse/{orgnr}/{id}\n  method: get\n  operationId: getMellombalanse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regnskapsregisteret/regnskap/aarsregnskap/mellombalanse/{orgnr}/aar\n  method: get\n  operationId: getAvailableMellombalanse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regnskapsregisteret/regnskap/aarsregnskap/kopi/{orgnr}/{aar}\n  method: get\n  operationId: getAarsregnskapCopy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regnskapsregisteret/regnskap/aarsregnskap/kopi/{orgnr}/aar\n  method: get\n  operationId:\
  \ getAvailableAarsregnskap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/brreg-no/agentic-access/brreg-no-agentic-access.yml
summary_line: 49 operations · 1 acting
tags:
- Government
- Business Registry
- Open Data
- Norway
- Company Data
- Public Sector
- Financial Statements
---
