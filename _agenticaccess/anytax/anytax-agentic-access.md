---
acting_count: 35
action_class_counts:
  acting: 35
  connected: 30
api_specs:
- filename: anytax-country-api-api-openapi.yml
  format: yaml
  label: AnyTax Country API
  slug: anytax-country-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-country-api-api-openapi.yml
- filename: anytax-elster-import-api-api-openapi.yml
  format: yaml
  label: AnyTax ELSTER Import API
  slug: anytax-elster-import-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-elster-import-api-api-openapi.yml
- filename: anytax-estimator-api-openapi.yml
  format: yaml
  label: AnyTax Estimator API
  slug: anytax-estimator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-estimator-api-openapi.yml
- filename: anytax-filing-api-api-openapi.yml
  format: yaml
  label: AnyTax Filing API
  slug: anytax-filing-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-filing-api-api-openapi.yml
- filename: anytax-filing-eligibility-check-api-openapi.yml
  format: yaml
  label: AnyTax Filing Eligibility Check API
  slug: anytax-filing-eligibility-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-filing-eligibility-check-api-openapi.yml
- filename: anytax-navigation-api-api-openapi.yml
  format: yaml
  label: AnyTax Navigation API
  slug: anytax-navigation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-navigation-api-api-openapi.yml
- filename: anytax-partner-platform-api-openapi.yml
  format: yaml
  label: AnyTax Partner platform API
  slug: anytax-partner-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-partner-platform-api-openapi.yml
- filename: anytax-public-api-api-openapi.yml
  format: yaml
  label: AnyTax Public API
  slug: anytax-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-public-api-api-openapi.yml
- filename: anytax-question-api-api-openapi.yml
  format: yaml
  label: AnyTax Question API
  slug: anytax-question-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-question-api-api-openapi.yml
- filename: anytax-scenario-api-api-openapi.yml
  format: yaml
  label: AnyTax Scenario API
  slug: anytax-scenario-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-scenario-api-api-openapi.yml
- filename: anytax-tax-saving-tip-api-api-openapi.yml
  format: yaml
  label: AnyTax Tax Saving Tip API
  slug: anytax-tax-saving-tip-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-tax-saving-tip-api-api-openapi.yml
- filename: anytax-user-api-api-openapi.yml
  format: yaml
  label: AnyTax User API
  slug: anytax-user-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-user-api-api-openapi.yml
- filename: anytax-wage-tax-api-api-openapi.yml
  format: yaml
  label: AnyTax Wage Tax API
  slug: anytax-wage-tax-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-wage-tax-api-api-openapi.yml
- filename: anytax-answer-api-api-openapi.yml
  format: yaml
  label: AnyTax Answer API
  slug: anytax-answer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-answer-api-api-openapi.yml
- filename: anytax-auth-api-api-openapi.yml
  format: yaml
  label: AnyTax Auth API
  slug: anytax-auth-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-auth-api-api-openapi.yml
- filename: anytax-eur-api-api-openapi.yml
  format: yaml
  label: AnyTax EÜR API
  slug: anytax-eur-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-eur-api-api-openapi.yml
- filename: anytax-supporting-documents-api-openapi.yml
  format: yaml
  label: AnyTax Supporting documents API
  slug: anytax-supporting-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-supporting-documents-api-openapi.yml
consequence_counts:
  physical: 2
  read: 30
  safety-critical: 6
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: AnyTax Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/answer/{filingUUID}/section/{sectionUUID}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/auth/request-password-reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/auth/reset-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/auth/reset-password-authenticated
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/auth/reset-password-with-otp
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/vast/authorizations/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/auth/send-otp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/partner/users/register
operation_count: 65
overview: 'AnyTax exposes 65 API operations that an AI agent could call, of which 35 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 27 write, 2 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AnyTax
provider_slug: anytax
slug: anytax-agentic-access
source_filename: anytax-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/anytax-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 65\n  by_action_class:\n    connected: 30\n    acting: 35\n  by_consequence:\n    read: 30\n    write: 27\n    safety-critical: 6\n    physical: 2\n  human_in_the_loop_required: 6\noperations:\n- path: /public/status\n  method: get\n  operationId: PublicController_getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/health\n  method: get\n  operationId: PublicController_getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/user/me/settings\n  method: get\n  operationId: UserApiController_getUserSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/me/settings\n  method: put\n  operationId: UserApiController_updateUserSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user/me/onboarding-consent/status\n  method: get\n  operationId: UserApiController_getOnboardingConsentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/me/onboarding-consent\n  method: post\n  operationId: UserApiController_submitOnboardingConsent\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user/me/profile\n  method: put\n  operationId: UserApiController_updateUserProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user/me/identity-verification/status\n  method: get\n  operationId: UserApiController_getIdentityVerificationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/me/identity-verification/link\n  method: post\n\
  \  operationId: UserApiController_getIdentityVerificationLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/me/support\n  method: post\n  operationId: UserApiController_submitSupportRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user/me/account-closure-request\n  method: post\n  operationId: UserApiController_requestAccountClosure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/register\n\
  \  method: post\n  operationId: AuthApiController_registerWithOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/login\n  method: post\n  operationId: AuthApiController_loginWithOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/verify-otp\n  method: post\n  operationId: AuthApiController_verifyOTPAndLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/reset-password-with-otp\n  method: post\n  operationId: AuthApiController_resetPasswordWithOTP\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/auth/refresh\n  method: post\n  operationId: AuthApiController_refreshBearerToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/request-password-reset\n  method: post\n  operationId: AuthApiController_requestPasswordReset\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/auth/reset-password\n  method: post\n  operationId: AuthApiController_resetPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/auth/reset-password-authenticated\n  method: post\n  operationId: AuthApiController_resetPasswordAuthenticated\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/auth/send-otp\n  method: post\n  operationId: AuthApiController_sendOTP\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/me\n  method: get\n  operationId: AuthApiController_getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/logout\n  method: post\n  operationId: AuthApiController_logout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/filing\n  method: post\n  operationId: FilingApiController_createFiling\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/filing\n  method: get\n  operationId: FilingApiController_getAllFilings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filing/{filingUUID}\n  method: get\n  operationId: FilingApiController_getFilingByUUID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/v1/filing/{filingUUID}\n  method: delete\n  operationId: FilingApiController_deleteFiling\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/filing/{filingUUID}/calculation\n  method: get\n  operationId: FilingApiController_getFilingCalculation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filing/{filingUUID}/tax-assessment/result\n  method: get\n  operationId: FilingApiController_getFilingTaxAssessmentResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filing/{filingUUID}/production-file\n\
  \  method: get\n  operationId: FilingApiController_getFilingProductionFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filing/{filingUUID}/confirm\n  method: post\n  operationId: FilingApiController_confirmFiling\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/answer/{filingUUID}/{questionUUID}\n  method: put\n  operationId: AnswerApiController_updateAnswer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/answer/{filingUUID}/{questionUUID}/one-more\n  method: post\n  operationId: AnswerApiController_createOneMoreAnswer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/answer/{filingUUID}/prefill\n  method: post\n  operationId: AnswerApiController_prefill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/answer/{filingUUID}/prefill\n  method: get\n  operationId: AnswerApiController_getPrefill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/answer/prefill-sources\n  method: get\n  operationId: AnswerApiController_prefillSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/answer/{filingUUID}/prefill-from-filing\n  method: post\n  operationId: AnswerApiController_prefillFromFiling\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/answer/{filingUUID}/prefill-decline\n  method: post\n  operationId: AnswerApiController_prefillDecline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/answer/{filingUUID}/questions/{questionUUID}/viewed\n  method: post\n  operationId: AnswerApiController_markQuestionViewed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/answer/{filingUUID}/section/{sectionUUID}/reset\n  method: delete\n  operationId: AnswerApiController_resetSectionAnswers\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/question/{filingUUID}/current\n\
  \  method: get\n  operationId: QuestionApiController_getCurrentQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/question/{filingUUID}/next\n  method: get\n  operationId: QuestionApiController_getNextQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/question/{filingUUID}/back\n  method: get\n  operationId: QuestionApiController_getPreviousQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/question/{filingUUID}/section/{sectionUUID}\n  method: get\n  operationId: QuestionApiController_getQuestionsBySection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/question/{filingUUID}/{questionUUID}\n  method: get\n  operationId: QuestionApiController_getQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/scenarios\n  method: get\n  operationId: ScenarioApiController_getScenarios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/scenarios/{scenarioUUID}\n  method: get\n  operationId: ScenarioApiController_getScenarioByUUID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/wage-tax/process-document\n  method: post\n  operationId: WageTaxApiController_processDocumentOcr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/navigation/sections/{filingUUID}\n  method: get\n  operationId: NavigationApiController_getQuestionaryMenu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tax-saving-tip/{filingUUID}\n  method: get\n  operationId: getTaxSavingTips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filing-eligibility-check/questions\n  method: get\n  operationId: FilingEligibilityCheckApiController_getQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filing-eligibility-check/evaluate\n\
  \  method: post\n  operationId: FilingEligibilityCheckApiController_evaluate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/filing-eligibility-check/notify\n  method: post\n  operationId: FilingEligibilityCheckApiController_notify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partner/users/login\n  method: post\n  operationId: PartnerApiController_partnerUserLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partner/users/register\n  method: post\n  operationId: PartnerApiController_partnerUserRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partner/sso/token\n  method: post\n  operationId: PartnerApiController_createSsoCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/countries\n  method: get\n\
  \  operationId: getCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eur/{filingUUID}/preview\n  method: post\n  operationId: EurApiController_preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eur/{filingUUID}/meal-destinations\n  method: get\n  operationId: EurApiController_mealDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vast/{filingUUID}/authorizations\n  method: get\n  operationId: VastApiController_getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vast/{filingUUID}/authorizations\n  method: post\n\
  \  operationId: VastApiController_request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/vast/{filingUUID}/import\n  method: post\n  operationId: VastApiController_importWageCertificates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/vast/authorizations/{id}/activate\n  method: post\n  operationId: VastApiController_activate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/vast/authorizations/{id}\n  method: delete\n  operationId: VastApiController_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /estimator\n  method: get\n  operationId: EstimatorController_getEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estimator/all\n  method: get\n  operationId: EstimatorController_getAllFilings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/anytax/agentic-access/anytax-agentic-access.yml
summary_line: 65 operations · 35 acting · 6 human-in-the-loop
tags:
- Company
- Fintech
- Tax
- Integration
- Banking
- Tax Planning
- White Label
- Compliance
---
