---
acting_count: 156
action_class_counts:
  acting: 156
  connected: 134
api_specs:
- filename: iit-kanpur-article-requests-api-openapi.yml
  format: yaml
  label: IIT Kanpur PKK Library Koha REST API
  slug: iit-kanpur-koha-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iit-kanpur/openapi/iit-kanpur-article-requests-api-openapi.yml
- filename: iit-kanpur-oai-pmh-api-openapi.yml
  format: yaml
  label: IIT Kanpur PKK Library OAI-PMH API
  slug: iit-kanpur-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iit-kanpur/openapi/iit-kanpur-oai-pmh-api-openapi.yml
- filename: iit-kanpur-oauth-api-openapi.yml
  format: yaml
  label: Indian Institute of Technology Kanpur OAUTH API
  slug: iit-kanpur-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iit-kanpur/openapi/iit-kanpur-oauth-api-openapi.yml
- filename: iit-kanpur-2-fa-api-openapi.yml
  format: yaml
  label: Indian Institute of Technology Kanpur 2 FA API
  slug: iit-kanpur-2-fa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iit-kanpur/openapi/iit-kanpur-2-fa-api-openapi.yml
consequence_counts:
  physical: 19
  read: 134
  write: 137
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Indian Institute of Technology Kanpur Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /acquisitions/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /acquisitions/orders/{order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /acquisitions/orders/{order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /auth/otp/token_delivery
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkouts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkouts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkouts/{checkout_id}/renewal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkouts/{checkout_id}/renewals
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/patrons/{patron_id}/checkouts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/patrons/{patron_id}/checkouts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /public/patrons/{patron_id}/guarantors/can_see_charges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /public/patrons/{patron_id}/guarantors/can_see_checkouts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /suggestions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /suggestions/{suggestion_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /suggestions/{suggestion_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfer_limits
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /transfer_limits/batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfer_limits/batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /transfer_limits/{limit_id}
operation_count: 290
overview: 'Indian Institute of Technology Kanpur exposes 290 API operations that an AI agent could call, of which 156 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 134 read, 137 write, and 19 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Indian Institute of Technology Kanpur
provider_slug: iit-kanpur
slug: iit-kanpur-agentic-access
source_filename: iit-kanpur-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/iit-kanpur-2-fa-api-openapi.yml, openapi/iit-kanpur-article-requests-api-openapi.yml,\n  openapi/iit-kanpur-authorised-value-categories-api-openapi.yml, openapi/iit-kanpur-authorised-values-api-openapi.yml,\n  openapi/iit-kanpur-authorities-api-openapi.yml, openapi/iit-kanpur-baskets-api-openapi.yml,\n  openapi/iit-kanpur-batch-import-profiles-api-openapi.yml, openapi/iit-kanpur-biblios-api-openapi.yml,\n  openapi/iit-kanpur-bookings-api-openapi.yml, openapi/iit-kanpur-cash-registers-api-openapi.yml,\n  openapi/iit-kanpur-cashups-api-openapi.yml, openapi/iit-kanpur-checkouts-api-openapi.yml,\n  openapi/iit-kanpur-circulation-rules-api-openapi.yml, openapi/iit-kanpur-cities-api-openapi.yml,\n  openapi/iit-kanpur-clubs-api-openapi.yml, openapi/iit-kanpur-desks-api-openapi.yml, openapi/iit-kanpur-erm-agreements-api-openapi.yml,\n  openapi/iit-kanpur-erm-config-api-openapi.yml, openapi/iit-kanpur-erm-counter-files-api-openapi.yml,\n\
  \  openapi/iit-kanpur-erm-counter-logs-api-openapi.yml, openapi/iit-kanpur-erm-counter-registry-api-openapi.yml,\n  openapi/iit-kanpur-erm-default-usage-reports-api-openapi.yml, openapi/iit-kanpur-erm-documents-api-openapi.yml,\n  openapi/iit-kanpur-erm-eholdings-packages-api-openapi.yml, openapi/iit-kanpur-erm-eholdings-resources-api-openapi.yml,\n  openapi/iit-kanpur-erm-eholdings-titles-api-openapi.yml, openapi/iit-kanpur-erm-licences-api-openapi.yml,\n  openapi/iit-kanpur-erm-sushi-service-api-openapi.yml, openapi/iit-kanpur-erm-usage-data-providers-api-openapi.yml,\n  openapi/iit-kanpur-erm-usage-databases-api-openapi.yml, openapi/iit-kanpur-erm-usage-items-api-openapi.yml,\n  openapi/iit-kanpur-erm-usage-platforms-api-openapi.yml, openapi/iit-kanpur-erm-usage-reports-api-openapi.yml,\n  openapi/iit-kanpur-erm-usage-titles-api-openapi.yml, openapi/iit-kanpur-erm-users-api-openapi.yml,\n  openapi/iit-kanpur-funds-api-openapi.yml, openapi/iit-kanpur-holds-api-openapi.yml, openapi/iit-kanpur-identity-providers-api-openapi.yml,\n\
  \  openapi/iit-kanpur-ill-backends-api-openapi.yml, openapi/iit-kanpur-ill-batches-api-openapi.yml,\n  openapi/iit-kanpur-ill-batchstatuses-api-openapi.yml, openapi/iit-kanpur-ill-requests-api-openapi.yml,\n  openapi/iit-kanpur-import-batches-api-openapi.yml, openapi/iit-kanpur-item-groups-api-openapi.yml,\n  openapi/iit-kanpur-item-types-api-openapi.yml, openapi/iit-kanpur-items-api-openapi.yml, openapi/iit-kanpur-jobs-api-openapi.yml,\n  openapi/iit-kanpur-libraries-api-openapi.yml, openapi/iit-kanpur-macros-api-openapi.yml, openapi/iit-kanpur-oai-pmh-api-openapi.yml,\n  openapi/iit-kanpur-oauth-api-openapi.yml, openapi/iit-kanpur-orders-api-openapi.yml, openapi/iit-kanpur-patron-categories-api-openapi.yml,\n  openapi/iit-kanpur-patrons-api-openapi.yml, openapi/iit-kanpur-preservation-api-openapi.yml,\n  openapi/iit-kanpur-quotes-api-openapi.yml, openapi/iit-kanpur-recalls-api-openapi.yml, openapi/iit-kanpur-return-claims-api-openapi.yml,\n  openapi/iit-kanpur-rotas-api-openapi.yml,\
  \ openapi/iit-kanpur-search-filters-api-openapi.yml,\n  openapi/iit-kanpur-smtp-servers-api-openapi.yml, openapi/iit-kanpur-suggestions-api-openapi.yml,\n  openapi/iit-kanpur-tickets-api-openapi.yml, openapi/iit-kanpur-transfer-limits-api-openapi.yml,\n  openapi/iit-kanpur-vendors-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 290\n  by_action_class:\n    acting: 156\n    connected: 134\n  by_consequence:\n    physical: 19\n    write: 137\n    read: 134\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/otp/token_delivery\n  method: post\n  operationId: send_otp_token\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/two-factor/registration\n  method: post\n  operationId: TwoFactorRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/two-factor/registration/verification\n  method: post\n  operationId: TwoFactorRegisterVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /article_requests/{article_request_id}\n  method: delete\n  operationId:\
  \ cancelArticleRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/patrons/{patron_id}/article_requests/{article_request_id}\n  method: delete\n  operationId: publicCancelPatronArticleRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /authorised_value_categories\n  method: get\n  operationId: listAuthorisedValueCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /authorised_value_categories/{authorised_value_category_name}/authorised_values\n\
  \  method: get\n  operationId: listAuthorisedValues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /authorities\n  method: get\n  operationId: listAuthorities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /authorities\n  method: post\n  operationId: addAuthority\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /authorities/{authority_id}\n  method: delete\n  operationId: deleteAuthority\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /authorities/{authority_id}\n  method: get\n  operationId: getAuthority\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /authorities/{authority_id}\n  method: put\n  operationId: updateAuthority\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /acquisitions/baskets/managers\n  method: get\n  operationId: listBasketsManagers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /import_batch_profiles\n  method: get\n  operationId:\
  \ listImportBatchProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /import_batch_profiles\n  method: post\n  operationId: addImportBatchProfiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /import_batch_profiles/{import_batch_profile_id}\n  method: delete\n  operationId: deleteImportBatchProfiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /import_batch_profiles/{import_batch_profile_id}\n  method:\
  \ put\n  operationId: editImportBatchProfiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /biblios\n  method: get\n  operationId: listBiblio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /biblios\n  method: post\n  operationId: addBiblio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /biblios/{biblio_id}\n  method: delete\n  operationId: deleteBiblio\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /biblios/{biblio_id}\n  method: get\n  operationId: getBiblio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /biblios/{biblio_id}\n  method: put\n  operationId: updateBiblio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /biblios/{biblio_id}/items\n  method: get\n  operationId: getBiblioItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /biblios/{biblio_id}/items\n  method: post\n  operationId: addBiblioItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /biblios/{biblio_id}/items/{item_id}\n  method: put\n  operationId: updateBiblioItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /biblios/{biblio_id}/merge\n  method: post\n  operationId: mergeBiblios\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /biblios/{biblio_id}/pickup_locations\n  method: get\n  operationId: getBiblioPickupLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/biblios/{biblio_id}\n  method: get\n  operationId: getBiblioPublic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/biblios/{biblio_id}/items\n  method: get\n  operationId: getBiblioItemsPublic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/biblios/{biblio_id}/ratings\n  method: post\n  operationId: setBiblioRating\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /biblios/{biblio_id}/bookings\n  method: get\n  operationId: getBiblioBookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bookings\n  method: get\n  operationId: listBookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bookings\n  method: post\n  operationId: addBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bookings/{booking_id}\n  method:\
  \ delete\n  operationId: deleteBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bookings/{booking_id}\n  method: get\n  operationId: getBooking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bookings/{booking_id}\n  method: put\n  operationId: updateBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /libraries/{library_id}/cash_registers\n  method: get\n  operationId: listLibraryCashRegisters\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cash_registers/{cash_register_id}/cashups\n  method: get\n  operationId: listCashups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cashups/{cashup_id}\n  method: get\n  operationId: getCashup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /biblios/{biblio_id}/checkouts\n  method: get\n  operationId: listBiblioCheckouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkouts\n  method: get\n  operationId: listCheckouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /checkouts\n  method: post\n  operationId: addCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkouts/availability\n  method: get\n  operationId: availabilityCheckouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkouts/{checkout_id}\n  method: get\n  operationId: getCheckout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkouts/{checkout_id}/allows_renewal\n  method: get\n  operationId: allows_renewalCheckout\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkouts/{checkout_id}/renewal\n  method: post\n  operationId: renewCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkouts/{checkout_id}/renewals\n  method: get\n  operationId: getRenewals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkouts/{checkout_id}/renewals\n  method: post\n  operationId: renewsCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /patrons/{patron_id}/checkouts\n  method: get\n  operationId: getPatronCheckouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/checkouts/availability\n  method: get\n  operationId: availabilityCheckoutsPublic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/patrons/{patron_id}/checkouts\n  method: post\n  operationId: addCheckoutPublic\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /circulation-rules/kinds\n  method: get\n  operationId: getCirculationRuleKinds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cities\n  method: get\n  operationId: listCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cities\n  method: post\n  operationId: addCity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cities/{city_id}\n  method: delete\n  operationId: deleteCity\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cities/{city_id}\n  method: get\n  operationId: getCity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cities/{city_id}\n  method: put\n  operationId: updateCity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clubs/{club_id}/holds\n  method: post\n  operationId: addClubHold\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /libraries/{library_id}/desks\n  method: get\n  operationId: listLibraryDesks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/agreements\n  method: get\n  operationId: listErmAgreements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/agreements\n  method: post\n  operationId: addErmAgreements\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/agreements/{agreement_id}\n  method: delete\n\
  \  operationId: deleteErmAgreements\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/agreements/{agreement_id}\n  method: get\n  operationId: getErmAgreements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/agreements/{agreement_id}\n  method: put\n  operationId: updateErmAgreements\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/config\n  method: get\n  operationId: getERMconfig\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/counter_files\n  method: get\n  operationId: listErmCounterFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/counter_files/{erm_counter_files_id}\n  method: delete\n  operationId: deleteERMCounterFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/counter_files/{erm_counter_files_id}/file/content\n  method: get\n  operationId: downloadCounterFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /erm/counter_logs\n  method: get\n  operationId: listErmCounterLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/counter_registry\n  method: get\n  operationId: listCounterRegisteredPlatforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/default_usage_reports\n  method: get\n  operationId: listErmDefaultUsageReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/default_usage_reports\n  method: post\n  operationId: addErmDefaultUsageReports\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /erm/default_usage_reports/{erm_default_usage_report_id}\n  method: delete\n  operationId: deleteERMDefaultUsageReports\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/documents/{document_id}/file/content\n  method: get\n  operationId: downloadErmDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/eholdings/{provider}/packages\n  method: get\n  operationId: listErmEHoldingsPackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/eholdings/{provider}/packages\n\
  \  method: post\n  operationId: addErmEHoldingsPackages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/eholdings/{provider}/packages/{package_id}\n  method: delete\n  operationId: deleteErmEHoldingsPackages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/eholdings/{provider}/packages/{package_id}\n  method: get\n  operationId: getErmEHoldingsPackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/eholdings/{provider}/packages/{package_id}\n\
  \  method: patch\n  operationId: editErmEHoldingsPackages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/eholdings/{provider}/packages/{package_id}\n  method: put\n  operationId: updateErmEHoldingsPackages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/eholdings/{provider}/packages/{package_id}/resources\n  method: get\n  operationId: listErmEHoldingsPackagesResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /erm/eholdings/{provider}/resources\n  method: get\n  operationId: listErmEHoldingsResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/eholdings/{provider}/resources/{resource_id}\n  method: get\n  operationId: getErmEHoldingsResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/eholdings/{provider}/resources/{resource_id}\n  method: patch\n  operationId: editErmEHoldingsResources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/eholdings/local/titles/import\n  method: post\n  operationId: importErmEHoldingsTitles\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/eholdings/{provider}/titles\n  method: get\n  operationId: listErmEHoldingsTitles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/eholdings/{provider}/titles\n  method: post\n  operationId: addErmEHoldingsTitles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/eholdings/{provider}/titles/{title_id}\n  method: delete\n  operationId: deleteErmEHoldingsTitles\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/eholdings/{provider}/titles/{title_id}\n  method: get\n  operationId: getErmEHoldingsTitles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/eholdings/{provider}/titles/{title_id}\n  method: put\n  operationId: updateErmEHoldingsTitles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/eholdings/{provider}/titles/{title_id}/resources\n  method: get\n  operationId:\
  \ listErmEHoldingsTitlesResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/licenses\n  method: get\n  operationId: listErmLicenses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/licenses\n  method: post\n  operationId: addERMLicenses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/licenses/{license_id}\n  method: delete\n  operationId: deleteERMlicenses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/licenses/{license_id}\n  method: get\n  operationId: getERMlicense\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/licenses/{license_id}\n  method: put\n  operationId: updateERMlicenses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erm/sushi_service\n  method: get\n  operationId: getSushiService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/usage_data_providers\n  method: get\n  operationId: listErmUsageDataProviders\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erm/usage_data_providers\n  method: post\n  operationId: addErmUsageDataProviders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (87 KB total) ---\n# Full source: https://artifacts.apis.io/iit-kanpur/agentic-access/iit-kanpur-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/iit-kanpur/agentic-access/iit-kanpur-agentic-access.yml
summary_line: 290 operations · 156 acting
tags:
- Education
- Higher Education
- University
- Institute of Technology
- India
- Research
- Library
- Library Catalog
- Metadata
- Open Access
- OAI-PMH
- Koha
---
