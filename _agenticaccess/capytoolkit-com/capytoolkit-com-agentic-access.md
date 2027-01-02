---
acting_count: 15
action_class_counts:
  acting: 15
api_specs:
- filename: capytoolkit-com-audit-api-openapi.yml
  format: yaml
  label: CapyToolkit Audit API
  slug: capytoolkit-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-audit-api-openapi.yml
- filename: capytoolkit-com-brand-kit-api-openapi.yml
  format: yaml
  label: CapyToolkit Brand Kit API
  slug: capytoolkit-com-brand-kit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-brand-kit-api-openapi.yml
- filename: capytoolkit-com-capture-api-openapi.yml
  format: yaml
  label: CapyToolkit Capture API
  slug: capytoolkit-com-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-capture-api-openapi.yml
- filename: capytoolkit-com-company-api-openapi.yml
  format: yaml
  label: CapyToolkit Company API
  slug: capytoolkit-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-company-api-openapi.yml
- filename: capytoolkit-com-company-profile-api-openapi.yml
  format: yaml
  label: CapyToolkit Company Profile API
  slug: capytoolkit-com-company-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-company-profile-api-openapi.yml
- filename: capytoolkit-com-epr-api-openapi.yml
  format: yaml
  label: CapyToolkit Epr API
  slug: capytoolkit-com-epr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-epr-api-openapi.yml
- filename: capytoolkit-com-eu-tenders-api-openapi.yml
  format: yaml
  label: CapyToolkit Eu Tenders API
  slug: capytoolkit-com-eu-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-eu-tenders-api-openapi.yml
- filename: capytoolkit-com-pay-transparency-api-openapi.yml
  format: yaml
  label: CapyToolkit Pay Transparency API
  slug: capytoolkit-com-pay-transparency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-pay-transparency-api-openapi.yml
- filename: capytoolkit-com-pdf-accessibility-api-openapi.yml
  format: yaml
  label: CapyToolkit Pdf Accessibility API
  slug: capytoolkit-com-pdf-accessibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-pdf-accessibility-api-openapi.yml
- filename: capytoolkit-com-pdf-api-openapi.yml
  format: yaml
  label: CapyToolkit PDF API
  slug: capytoolkit-com-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-pdf-api-openapi.yml
- filename: capytoolkit-com-permits-api-openapi.yml
  format: yaml
  label: CapyToolkit Permits API
  slug: capytoolkit-com-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-permits-api-openapi.yml
- filename: capytoolkit-com-ppwr-api-openapi.yml
  format: yaml
  label: CapyToolkit Ppwr API
  slug: capytoolkit-com-ppwr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-ppwr-api-openapi.yml
- filename: capytoolkit-com-recall-api-openapi.yml
  format: yaml
  label: CapyToolkit Recall API
  slug: capytoolkit-com-recall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-recall-api-openapi.yml
- filename: capytoolkit-com-score-api-openapi.yml
  format: yaml
  label: CapyToolkit Score API
  slug: capytoolkit-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-score-api-openapi.yml
- filename: capytoolkit-com-seo-api-openapi.yml
  format: yaml
  label: CapyToolkit Seo API
  slug: capytoolkit-com-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-seo-api-openapi.yml
consequence_counts:
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CapyToolkit Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'CapyToolkit exposes 15 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CapyToolkit
provider_slug: capytoolkit-com
slug: capytoolkit-com-agentic-access
source_filename: capytoolkit-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/capytoolkit-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 15\n  by_consequence:\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /company\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audit\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /score\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /capture\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pdf\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /pdf-accessibility\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pay-transparency\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /eu-tenders\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /brand-kit\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company-profile\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /permits\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /epr\n  method: post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /seo\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ppwr\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recall\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/capytoolkit-com/agentic-access/capytoolkit-com-agentic-access.yml
summary_line: 15 operations · 15 acting
tags:
- Company
- Company Data
- Compliance
- Web Audits
- PDF
- Data Extraction
- SEO
- Developer Tools
---
