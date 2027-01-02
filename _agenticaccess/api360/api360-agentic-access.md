---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 38
api_specs:
- filename: api360-spl-national-address-openapi.yml
  format: yaml
  label: SPL National Address
  slug: spl-national-address
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-spl-national-address-openapi.yml
- filename: api360-mofeed-employment-services-openapi.yml
  format: yaml
  label: Mofeed Employment Services
  slug: mofeed-employment-services
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-mofeed-employment-services-openapi.yml
- filename: api360-real-estates-deeds-openapi.yml
  format: yaml
  label: Real Estates Deeds
  slug: real-estates-deeds
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-real-estates-deeds-openapi.yml
- filename: api360-mobile-number-verification-openapi.yml
  format: yaml
  label: Mobile number verification
  slug: mobile-number-verification
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-mobile-number-verification-openapi.yml
- filename: api360-power-of-attorney-openapi.yml
  format: yaml
  label: Power Of Attorney
  slug: power-of-attorney
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-power-of-attorney-openapi.yml
- filename: api360-elm-yakeen-digital-card-openapi.yml
  format: yaml
  label: Elm Yakeen Digital Card
  slug: elm-yakeen-digital-card
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-elm-yakeen-digital-card-openapi.yml
- filename: api360-neotek-open-banking-openapi.yml
  format: yaml
  label: Neotek Open Banking
  slug: neotek-open-banking
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-neotek-open-banking-openapi.yml
- filename: api360-etimad-openapi.yml
  format: yaml
  label: Etimad
  slug: etimad
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-etimad-openapi.yml
- filename: api360-elm-nafath-openapi.yml
  format: yaml
  label: ELM - Nafath
  slug: elm-nafath
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-elm-nafath-openapi.yml
- filename: api360-deewan-sms-openapi.yml
  format: yaml
  label: DEEWAN - SMS
  slug: deewan-sms
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-deewan-sms-openapi.yml
- filename: api360-sdaia-nafath-openapi.yml
  format: yaml
  label: SDAIA Nafath
  slug: sdaia-nafath
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-sdaia-nafath-openapi.yml
- filename: api360-commercial-registration-openapi.yml
  format: yaml
  label: Commercial Registration
  slug: commercial-registration
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-commercial-registration-openapi.yml
- filename: api360-yakeen-openapi.yml
  format: yaml
  label: Yakeen
  slug: yakeen
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-yakeen-openapi.yml
- filename: api360-article-of-association-company-contracts-services-openapi.yml
  format: yaml
  label: Article of Association -Company contracts services
  slug: article-of-association-company-contracts-services
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-article-of-association-company-contracts-services-openapi.yml
- filename: api360-unifonic-sms-openapi.yml
  format: yaml
  label: UNIFONIC - SMS
  slug: unifonic-sms
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-unifonic-sms-openapi.yml
- filename: api360-elm-otp-openapi.yml
  format: yaml
  label: Elm OTP
  slug: elm-otp
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/api360-elm-otp-openapi.yml
consequence_counts:
  physical: 4
  read: 38
  write: 10
description: 'x-agentic-access as API360''s own OpenAPI contracts declare it, copied verbatim per operation (declared_by: contract). The contracts deliberately leave some writes unmarked; for those only, API Evangelist adds a recommended classification from the method and operation name (declared_by: api-evangelist-recommendation), which is not a provider claim.'
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: derived
name: API360 Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deewan-sms/v2/deewan/send-sms
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /elm-nafath/v2/elm-nafath/send-request
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /elm-otp/v1/elm-otp/send-otp-with-dynamic-template-operation
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /unitcfonic/v1/unifonic/messages
operation_count: 52
overview: 'API360 exposes 52 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read, 10 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: API360
provider_slug: api360
slug: api360-agentic-access
source_filename: api360-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource:\n- openapi/api360-article-of-association-company-contracts-services-openapi.yml\n- openapi/api360-commercial-registration-openapi.yml\n- openapi/api360-deewan-sms-openapi.yml\n- openapi/api360-elm-nafath-openapi.yml\n- openapi/api360-elm-otp-openapi.yml\n- openapi/api360-elm-yakeen-digital-card-openapi.yml\n- openapi/api360-etimad-openapi.yml\n- openapi/api360-mobile-number-verification-openapi.yml\n- openapi/api360-mofeed-employment-services-openapi.yml\n- openapi/api360-neotek-open-banking-openapi.yml\n- openapi/api360-power-of-attorney-openapi.yml\n- openapi/api360-real-estates-deeds-openapi.yml\n- openapi/api360-sdaia-nafath-openapi.yml\n- openapi/api360-spl-national-address-openapi.yml\n- openapi/api360-unifonic-sms-openapi.yml\n- openapi/api360-yakeen-openapi.yml\ndescription: 'x-agentic-access as API360''s own OpenAPI contracts declare it, copied verbatim per operation (declared_by: contract). The contracts\n  deliberately\
  \ leave some writes unmarked; for those only, API Evangelist adds a recommended classification from the method and operation name\n  (declared_by: api-evangelist-recommendation), which is not a provider claim.'\nprovider_policy:\n  source: https://api360.sa/api-commons/api360-catalogue-overlay.yml\n  rule: A GET or HEAD is declared connected/read. A POST that sends a message or an approval request to a person's phone is declared acting/physical\n    with a conditional human in the loop. Other writes are left unmarked.\nsummary:\n  operations: 52\n  declared_in_contract: 42\n  recommended_only: 10\n  by_action_class:\n    connected: 38\n    acting: 14\n  by_consequence:\n    read: 38\n    physical: 4\n    write: 10\n  declared_by_consequence:\n    read: 38\n    physical: 4\n  human_in_the_loop_required: 0\n  human_in_the_loop_conditional_declared: 4\nnotes:\n- sendPinCode (SPL National Address) is a GET the contract declares as read, while its description says it sends a one-time code to\
  \ a person's\n  phone. The declaration is reproduced as published.\n- nafathCheckStatus, nafathRetrieveRequestStatus and verifyMobileNumber are POSTs whose descriptions describe a lookup; the contract does not\n  classify them, so the recommendation stays at the cautious write level.\noperations:\n- path: /wathq-company-contracts/v2/ministry-of-commerce/company-contracts-info/{crNumber}\n  method: get\n  operationId: getCompanyContractsInfo\n  spec: openapi/api360-article-of-association-company-contracts-services-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /wathq-company-contracts/v2/ministry-of-commerce/company-contracts-manager/{crNumber}/{id}/{idType}\n  method: get\n  operationId: retrieveManagerInfoWithPermissions\n  spec: openapi/api360-article-of-association-company-contracts-services-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /wathq-company-contracts/v2/ministry-of-commerce/company-contracts-new-management/{crNationalNumber}\n\
  \  method: get\n  operationId: retrieveManagement\n  spec: openapi/api360-article-of-association-company-contracts-services-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /wathq-commercial-registration/v3/ministry-of-commerce/commercial-registration-new-related/{id}/{idType}\n  method: get\n  operationId: retrieveCrRelatedInfo\n  spec: openapi/api360-commercial-registration-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /wathq-commercial-registration/v3/ministry-of-commerce/commercial-registration-new-branches/{id}\n  method: get\n  operationId: returnsCrBranches\n  spec: openapi/api360-commercial-registration-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /wathq-commercial-registration/v3/ministry-of-commerce/commercial-registration-new-full-info/{id}\n  method: get\n  operationId:\
  \ retrievesCrFullInfo\n  spec: openapi/api360-commercial-registration-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /wathq-commercial-registration/v3/ministry-of-commerce/commercial-registration-new-managers/{id}\n  method: get\n  operationId: retrieveCrManagersInfo\n  spec: openapi/api360-commercial-registration-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /wathq-commercial-registration/v3/ministry-of-commerce/commercial-registration-new-status/{id}\n  method: get\n  operationId: retrieveCrStatus\n  spec: openapi/api360-commercial-registration-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /wathq-commercial-registration/v3/ministry-of-commerce/commercial-registration-new-owners/{id}\n  method: get\n  operationId: retrieveCrOwnersInfo\n  spec: openapi/api360-commercial-registration-openapi.yml\n\
  \  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /wathq-commercial-registration/v3/ministry-of-commerce/commercial-registration-new-info/{id}\n  method: get\n  operationId: retrievesCrInfo\n  spec: openapi/api360-commercial-registration-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /wathq-commercial-registration/v3/ministry-of-commerce/commercial-registration-capital/{id}\n  method: get\n  operationId: retrieveCrCapital\n  spec: openapi/api360-commercial-registration-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /deewan-sms/v2/deewan/send-sms\n  method: post\n  operationId: deewanSms\n  spec: openapi/api360-deewan-sms-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    escalation:\n      human-in-the-loop: conditional\n- path:\
  \ /elm-nafath/v2/elm-nafath/retrieve-jwk\n  method: get\n  operationId: nafathRetrieveJwk\n  spec: openapi/api360-elm-nafath-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /elm-nafath/v2/elm-nafath/send-request\n  method: post\n  operationId: nafathSendRequest\n  spec: openapi/api360-elm-nafath-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    escalation:\n      human-in-the-loop: conditional\n- path: /elm-nafath/v2/elm-nafath/retrieve-request-status\n  method: post\n  operationId: nafathRetrieveRequestStatus\n  spec: openapi/api360-elm-nafath-openapi.yml\n  declared_by: api-evangelist-recommendation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /elm-otp/v1/elm-otp/send-otp-with-dynamic-template-operation\n  method: post\n  operationId: sendOtpWithDynamicTemplate\n  spec: openapi/api360-elm-otp-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    escalation:\n      human-in-the-loop: conditional\n- path: /elm-yakeen/v1/elm-yakeen/refresh-request\n  method: put\n  operationId: refreshRequest\n  spec: openapi/api360-elm-yakeen-digital-card-openapi.yml\n  declared_by: api-evangelist-recommendation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /elm-yakeen/v1/elm-yakeen/retrieve-digital-card-information\n  method: get\n  operationId: retrieveDigitalCardInfo\n  spec: openapi/api360-elm-yakeen-digital-card-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n- path: /elm-yakeen/v1/elm-yakeen/create-request\n  method: post\n  operationId: createRequest\n  spec: openapi/api360-elm-yakeen-digital-card-openapi.yml\n  declared_by: api-evangelist-recommendation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /etimad/v1/ncgr/etimad-contracts-for-banks/{contractNumber}\n  method: get\n  operationId: getBankContractDetails\n  spec: openapi/api360-etimad-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /etimad/v1/ncgr/etimad-detailed-salary-certificates/{personalIdNum}\n  method: get\n  operationId: getDetailedSalaryCertificates\n  spec: openapi/api360-etimad-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n- path: /etimad/v1/ncgr/etimad-employees-salary-certificate-payslip\n  method: get\n  operationId: getEmployeesSalaryCertificatePayslip\n  spec: openapi/api360-etimad-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /tcc-sdaia-mobile-number/v1/sdaia/mobile-number-verification\n  method: post\n  operationId: verifyMobileNumber\n  spec: openapi/api360-mobile-number-verification-openapi.yml\n  declared_by: api-evangelist-recommendation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /masdr-mofeed/v1/gosi/employee-statistics/{molEstID}/{molEstOfficeID}\n  method: get\n  operationId: getEmployeeStatisticsDetails\n  spec: openapi/api360-mofeed-employment-services-openapi.yml\n\
  \  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /masdr-mofeed/v1/gosi/employment-status-platinum/{ninOrIqama}\n  method: get\n  operationId: getEmploymentStatusPlatinumPlusPackage\n  spec: openapi/api360-mofeed-employment-services-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /masdr-mofeed/v1/gosi/employment-status-silver/{ninOrIqama}\n  method: get\n  operationId: getEmploymentStatusGoldPackage\n  spec: openapi/api360-mofeed-employment-services-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /masdr-mofeed/v1/gosi/establishment-statistics/{registrationNumberOrUnifiedid}\n  method: get\n  operationId: delete\n  spec: openapi/api360-mofeed-employment-services-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /masdr-mofeed/v1/gosi/employment-status-gold/{ninOrIqama}\n\
  \  method: get\n  operationId: getEmploymentStatusPlatinumPackage\n  spec: openapi/api360-mofeed-employment-services-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /neotek/v2/neotek/bulk-verification-requests/{bulkRequestId}\n  method: get\n  operationId: getBulkVerificationResult\n  spec: openapi/api360-neotek-open-banking-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /neotek/v2/neotek/iban-basic-verify\n  method: get\n  operationId: ibanBasicVerify\n  spec: openapi/api360-neotek-open-banking-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /neotek/v2/neotek/bulk-iban-verification-request\n  method: post\n  operationId: bulkIbanVerificationRequest\n  spec: openapi/api360-neotek-open-banking-openapi.yml\n  declared_by: api-evangelist-recommendation\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /neotek/v2/neotek/iban-verification-request\n  method: post\n  operationId: ibanVerificationRequest\n  spec: openapi/api360-neotek-open-banking-openapi.yml\n  declared_by: api-evangelist-recommendation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wathq-power-of-attorney/v1/ministry-of-justice/power-of-attorney-info/{code}\n  method: get\n  operationId: verifyAttorneyDetails\n  spec: openapi/api360-power-of-attorney-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path:\
  \ /wathq-power-of-attorney/v1/ministry-of-justice/power-of-attorney-lookup\n  method: get\n  operationId: getAttorneyLookups\n  spec: openapi/api360-power-of-attorney-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /wathq-realestate/v1/ministry-of-justice/deed/{deedNumber}/{idNumber}/{idType}\n  method: get\n  operationId: getDeedInfo\n  spec: openapi/api360-real-estates-deeds-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /nafath/v2/sdaia/nafath-login\n  method: post\n  operationId: nafathLogin\n  spec: openapi/api360-sdaia-nafath-openapi.yml\n  declared_by: api-evangelist-recommendation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /nafath/v2/sdaia/nafath-login-v2\n  method: post\n  operationId: nafathLoginV2\n  spec: openapi/api360-sdaia-nafath-openapi.yml\n  declared_by: api-evangelist-recommendation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nafath/v2/sdaia/nafath-jwk/{keyId}\n  method: get\n  operationId: nafathJwk\n  spec: openapi/api360-sdaia-nafath-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /nafath/v2/sdaia/nafath-session\n  method: post\n  operationId: nafathSession\n  spec: openapi/api360-sdaia-nafath-openapi.yml\n  declared_by: api-evangelist-recommendation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nafath/v2/sdaia/nafath-check-status\n  method: post\n  operationId: nafathCheckStatus\n  spec: openapi/api360-sdaia-nafath-openapi.yml\n  declared_by: api-evangelist-recommendation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spl/v3/national-id\n  method: get\n  operationId: nationalAddressForIndividuals\n  spec: openapi/api360-spl-national-address-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /spl/v3/cr-number\n  method: get\n  operationId: nationalAddressByCrNumber\n  spec: openapi/api360-spl-national-address-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n- path: /spl/v3/otp/getpincode\n  method: get\n  operationId: sendPinCode\n  spec: openapi/api360-spl-national-address-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /spl/v3/getaddresses\n  method: get\n  operationId: getNationalAddressByPinCode\n  spec: openapi/api360-spl-national-address-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /unitcfonic/v1/unifonic/messages\n  method: post\n  operationId: sendSmsMessages\n  spec: openapi/api360-unifonic-sms-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    escalation:\n      human-in-the-loop: conditional\n- path: /yakeen/v1/elm/yakeen-address-info-saudi-by-nin\n  method: get\n  operationId: addressInfoSaudiByNin\n  spec: openapi/api360-yakeen-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n- path: /yakeen/v1/elm/yakeen-non-saudi-by-visa\n  method: get\n  operationId: getVisitorByVisa\n  spec: openapi/api360-yakeen-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /yakeen/v1/elm/yakeen-saudi-by-nin-v2\n  method: get\n  operationId: getSaudiByNinV2\n  spec: openapi/api360-yakeen-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /yakeen/v1/elm/yakeen-non-saudi-by-iqama-v2\n  method: get\n  operationId: getNonSaudiByIqamaV2\n  spec: openapi/api360-yakeen-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /yakeen/v1/elm/yakeen-non-saudi-by-iqama\n  method: get\n  operationId: getNonSaudiByIqama\n  spec: openapi/api360-yakeen-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path:\
  \ /yakeen/v1/elm/yakeen-saudi-by-nin\n  method: get\n  operationId: getSaudiByNin\n  spec: openapi/api360-yakeen-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n- path: /yakeen/v1/elm/yakeen-address-info-non-saudi-by-iqama\n  method: get\n  operationId: addressInfoNonSaudiByIqama\n  spec: openapi/api360-yakeen-openapi.yml\n  declared_by: contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n"
source_yaml_url: https://artifacts.apis.io/api360/agentic-access/api360-agentic-access.yml
summary_line: 52 operations · 14 acting
tags:
- Saudi Arabia
- API Marketplace
- Government APIs
- Open Banking
- Integration
- Digital Identity
- Business Registry
- National Address
- Employment Verification
- SMS
- Saudi Government
---
