---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 52
api_specs:
- filename: opencaselaw-ch-admin-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Admin API
  slug: opencaselaw-ch-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-admin-api-openapi.yml
- filename: opencaselaw-ch-analysis-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Analysis API
  slug: opencaselaw-ch-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-analysis-api-openapi.yml
- filename: opencaselaw-ch-billing-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Billing API
  slug: opencaselaw-ch-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-billing-api-openapi.yml
- filename: opencaselaw-ch-case-law-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Case Law API
  slug: opencaselaw-ch-case-law-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-case-law-api-openapi.yml
- filename: opencaselaw-ch-citation-graph-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Citation Graph API
  slug: opencaselaw-ch-citation-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-citation-graph-api-openapi.yml
- filename: opencaselaw-ch-citation-integrity-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Citation Integrity API
  slug: opencaselaw-ch-citation-integrity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-citation-integrity-api-openapi.yml
- filename: opencaselaw-ch-commentaries-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Commentaries API
  slug: opencaselaw-ch-commentaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-commentaries-api-openapi.yml
- filename: opencaselaw-ch-coverage-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Coverage API
  slug: opencaselaw-ch-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-coverage-api-openapi.yml
- filename: opencaselaw-ch-decision-structure-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Decision Structure API
  slug: opencaselaw-ch-decision-structure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-decision-structure-api-openapi.yml
- filename: opencaselaw-ch-exports-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Exports API
  slug: opencaselaw-ch-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-exports-api-openapi.yml
- filename: opencaselaw-ch-legislation-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Legislation API
  slug: opencaselaw-ch-legislation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-legislation-api-openapi.yml
- filename: opencaselaw-ch-materialien-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Materialien API
  slug: opencaselaw-ch-materialien-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-materialien-api-openapi.yml
- filename: opencaselaw-ch-research-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Research API
  slug: opencaselaw-ch-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-research-api-openapi.yml
- filename: opencaselaw-ch-scholarship-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Scholarship API
  slug: opencaselaw-ch-scholarship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-scholarship-api-openapi.yml
- filename: opencaselaw-ch-statutes-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Statutes API
  slug: opencaselaw-ch-statutes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-statutes-api-openapi.yml
consequence_counts:
  physical: 1
  read: 52
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenCaseLaw Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout
operation_count: 62
overview: 'OpenCaseLaw exposes 62 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 52 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenCaseLaw
provider_slug: opencaselaw-ch
slug: opencaselaw-ch-agentic-access
source_filename: opencaselaw-ch-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/opencaselaw-ch-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 62\n  by_action_class:\n    connected: 52\n    acting: 10\n  by_consequence:\n    read: 52\n    write: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /lookup\n  method: get\n  operationId: api_lookup_lookup_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tool/{name}\n  method: post\n  operationId: api_tool_call_tool__name__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tool\n  method: get\n  operationId: api_tool_list_tool_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decisions\n  method: get\n  operationId: api_search_decisions_decisions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decisions/{decision_id}\n  method: get\n  operationId: api_get_decision_decisions__decision_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /courts\n  method: get\n  operationId: api_list_courts_courts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrity/{decision_id}\n  method: get\n  operationId: api_integrity_proof_integrity__decision_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scraper-health\n  method: get\n  operationId: api_scraper_health_scraper_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statistics\n  method: get\n  operationId: api_get_statistics_statistics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /citations/{decision_id}\n  method: get\n  operationId: api_find_citations_citations__decision_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /appeal-chain/{decision_id}\n  method: get\n  operationId: api_find_appeal_chain_appeal_chain__decision_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leading-cases\n  method: get\n  operationId: api_find_leading_cases_leading_cases_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trends\n  method: get\n  operationId: api_analyze_legal_trend_trends_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mock-decision\n  method: post\n  operationId: api_mock_decision_mock_decision_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /laws/search\n  method: get\n  operationId: api_search_laws_laws_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /laws/{abbreviation}\n  method: get\n  operationId: api_get_law_laws__abbreviation__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /laws/{abbreviation}/{canton}\n  method: get\n  operationId: api_get_law_cantonal_path_laws__abbreviation___canton__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /amendment-ref\n  method: get\n  operationId: api_amendment_ref_amendment_ref_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /commentaries/search\n  method: get\n  operationId: api_search_commentaries_commentaries_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /commentaries/{abbreviation}\n  method: get\n  operationId: api_get_commentary_commentaries__abbreviation__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scholarship/search\n  method: get\n  operationId: api_search_scholarship_scholarship_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scholarship/sources\n  method: get\n  operationId: api_list_scholarship_sources_scholarship_sources_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scholarship/licenses\n  method: get\n  operationId: api_scholarship_licenses_scholarship_licenses_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scholarship/citation-stats\n  method: get\n  operationId: api_scholarship_citation_stats_scholarship_citation_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scholarship/cited-by-statute\n  method: get\n  operationId: api_scholarship_cited_by_statute_scholarship_cited_by_statute_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scholarship/cited-by-decision\n\
  \  method: get\n  operationId: api_scholarship_cited_by_decision_scholarship_cited_by_decision_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scholarship-fulltext\n  method: get\n  operationId: api_get_scholarship_full_text_scholarship_fulltext_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scholarship/{pub_id}\n  method: get\n  operationId: api_get_scholarship_scholarship__pub_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /materialien/{law_code}\n  method: get\n  operationId: api_get_materialien_materialien__law_code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /materialien\n  method: get\n  operationId: api_search_materialien_materialien_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /legislation/search\n  method: get\n  operationId: api_search_legislation_legislation_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /legislation/changes\n  method: get\n  operationId: api_browse_legislation_changes_legislation_changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /legislation/{lexfind_id}\n  method: get\n  operationId: api_get_legislation_legislation__lexfind_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /doctrine\n  method: get\n  operationId: api_get_doctrine_doctrine_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case-brief/{case}\n  method: get\n  operationId: api_get_case_brief_case_brief__case__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cite\n  method: get\n  operationId: api_cite_cite_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /attest\n  method: post\n  operationId: api_attest_attest_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /verify-claim\n  method: post\n  operationId: api_verify_claim_verify_claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decisions/{decision_id}/export.docx\n  method: get\n  operationId: api_export_docx_decisions__decision_id__export_docx_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decisions/{decision_id}/export.pdf\n  method: get\n  operationId: api_export_pdf_decisions__decision_id__export_pdf_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decisions/{decision_id}/export.bib\n\
  \  method: get\n  operationId: api_export_bibtex_decisions__decision_id__export_bib_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decisions/{decision_id}/export.ris\n  method: get\n  operationId: api_export_ris_decisions__decision_id__export_ris_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /atom/{court}.xml\n  method: get\n  operationId: api_atom_court_atom__court__xml_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erwaegung/{decision_id}/{e_number}\n  method: get\n  operationId: api_get_erwaegung_erwaegung__decision_id___e_number__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /relevant-erwaegung/{decision_id}\n  method: get\n  operationId: api_find_relevant_erwaegung_relevant_erwaegung__decision_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /article-purpose/{sr_number}/{article}\n  method: get\n  operationId: api_get_article_purpose_article_purpose__sr_number___article__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search-botschaft\n  method: get\n  operationId: api_search_botschaft_search_botschaft_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /article-history/{sr_number}/{article}\n  method: get\n  operationId: api_get_article_history_article_history__sr_number___article__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regeste/{decision_id}\n  method: get\n  operationId: api_get_regeste_regeste__decision_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /structure/{decision_id}\n  method: get\n  operationId: api_get_structure_structure__decision_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exam-question\n  method: get\n  operationId: api_generate_exam_question_exam_question_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quota/usage\n  method: get\n  operationId: api_quota_usage_quota_usage_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/portal\n  method: post\n  operationId: api_billing_portal_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/checkout\n  method: post\n  operationId: api_billing_checkout_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/webhook\n  method: post\n  operationId: api_billing_webhook_billing_webhook_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/validate\n  method: get\n  operationId: api_billing_validate_billing_validate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/license-for-session\n  method: get\n  operationId: api_billing_license_for_session_billing_license_for_session_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/verify\n  method: post\n  operationId: api_billing_verify_billing_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/strengthen\n  method: post\n  operationId: api_billing_strengthen_billing_strengthen_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/reflect\n  method: post\n  operationId: api_billing_reflect_billing_reflect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/find-support\n  method: post\n  operationId: api_billing_find_support_billing_find_support_post\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/admin\n  method: get\n  operationId: api_billing_admin_billing_admin_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/opencaselaw-ch/agentic-access/opencaselaw-ch-agentic-access.yml
summary_line: 62 operations · 10 acting
tags:
- Legal
- Open Data
- Switzerland
- Court Decisions
- Legislation
---
