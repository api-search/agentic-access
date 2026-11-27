---
acting_count: 102
action_class_counts:
  acting: 102
  connected: 258
api_specs:
- filename: infranest-audit-log-api-openapi.yml
  format: yaml
  label: InfraNest Audit Log API
  slug: infranest-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-audit-log-api-openapi.yml
- filename: infranest-authentication-api-openapi.yml
  format: yaml
  label: InfraNest Authentication API
  slug: infranest-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-authentication-api-openapi.yml
- filename: infranest-automations-api-openapi.yml
  format: yaml
  label: InfraNest Automations API
  slug: infranest-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-automations-api-openapi.yml
- filename: infranest-billing-api-openapi.yml
  format: yaml
  label: InfraNest Billing API
  slug: infranest-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-billing-api-openapi.yml
- filename: infranest-certificates-api-openapi.yml
  format: yaml
  label: InfraNest Certificates API
  slug: infranest-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-certificates-api-openapi.yml
- filename: infranest-cloud-api-openapi.yml
  format: yaml
  label: InfraNest Cloud API
  slug: infranest-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-cloud-api-openapi.yml
- filename: infranest-cost-api-openapi.yml
  format: yaml
  label: InfraNest Cost API
  slug: infranest-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-cost-api-openapi.yml
- filename: infranest-cost-reporting-api-openapi.yml
  format: yaml
  label: InfraNest Cost reporting API
  slug: infranest-cost-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-cost-reporting-api-openapi.yml
- filename: infranest-custom-fields-api-openapi.yml
  format: yaml
  label: InfraNest Custom fields API
  slug: infranest-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-custom-fields-api-openapi.yml
- filename: infranest-dns-api-openapi.yml
  format: yaml
  label: InfraNest DNS API
  slug: infranest-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-dns-api-openapi.yml
- filename: infranest-domains-api-openapi.yml
  format: yaml
  label: InfraNest Domains API
  slug: infranest-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-domains-api-openapi.yml
- filename: infranest-drop-catch-api-openapi.yml
  format: yaml
  label: InfraNest Drop Catch API
  slug: infranest-drop-catch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-drop-catch-api-openapi.yml
- filename: infranest-dynamic-ip-api-openapi.yml
  format: yaml
  label: InfraNest Dynamic IP API
  slug: infranest-dynamic-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-dynamic-ip-api-openapi.yml
- filename: infranest-endpoints-api-openapi.yml
  format: yaml
  label: InfraNest Endpoints API
  slug: infranest-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-endpoints-api-openapi.yml
- filename: infranest-integration-logs-api-openapi.yml
  format: yaml
  label: InfraNest Integration Logs API
  slug: infranest-integration-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-integration-logs-api-openapi.yml
- filename: infranest-integrations-api-openapi.yml
  format: yaml
  label: InfraNest Integrations API
  slug: infranest-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-integrations-api-openapi.yml
- filename: infranest-monitoring-api-openapi.yml
  format: yaml
  label: InfraNest Monitoring API
  slug: infranest-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-monitoring-api-openapi.yml
- filename: infranest-organizations-api-openapi.yml
  format: yaml
  label: InfraNest Organizations API
  slug: infranest-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-organizations-api-openapi.yml
- filename: infranest-webhooks-api-openapi.yml
  format: yaml
  label: InfraNest Webhooks API
  slug: infranest-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infranest/openapi/infranest-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 258
  safety-critical: 15
  write: 84
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 15
kind: agentic-access
layout: agentic-access
method: generated
name: InfraNest Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/auth/logout
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/alert-rule-overrides
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/alert-rules/{alertRule_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/alert-rules/{alertRule_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/backup-pricing
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/ignored-units
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/pricing
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/reset-pricing
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/untrack
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/organizations/{organization_id}/deploy-sources
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/organizations/{organization_id}/domains/{domain_id}/archive
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/organizations/{organization_id}/dynamic-ips/{dynamicIp_id}/address
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/organizations/{organization_id}/dynamic-ips/{dynamicIp_id}/agent
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/organizations/{organization_id}/dynamic-ips/{dynamicIp_id}/targets/{target_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/organizations/{organization_id}/sandbox/reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/organizations/{organization_id}/deploy-links
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/organizations/{organization_id}/deploy-links/{deployLink_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/organizations/{organization_id}/dynamic-ips/{dynamicIp_id}/recheck
operation_count: 360
overview: 'InfraNest exposes 360 API operations that an AI agent could call, of which 102 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 258 read, 84 write, 3 physical, and 15 safety-critical.


  15 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: InfraNest
provider_slug: infranest
slug: infranest-agentic-access
source_filename: infranest-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/infranest-audit-log-api-openapi.yml, openapi/infranest-authentication-api-openapi.yml,\n  openapi/infranest-automations-api-openapi.yml, openapi/infranest-billing-api-openapi.yml,\n  openapi/infranest-certificates-api-openapi.yml, openapi/infranest-cloud-api-openapi.yml, openapi/infranest-cost-api-openapi.yml,\n  openapi/infranest-cost-reporting-api-openapi.yml, openapi/infranest-custom-fields-api-openapi.yml,\n  openapi/infranest-dns-api-openapi.yml, openapi/infranest-domains-api-openapi.yml, openapi/infranest-drop-catch-api-openapi.yml,\n  openapi/infranest-dynamic-ip-api-openapi.yml, openapi/infranest-endpoints-api-openapi.yml,\n  openapi/infranest-integration-logs-api-openapi.yml, openapi/infranest-integrations-api-openapi.yml,\n  openapi/infranest-monitoring-api-openapi.yml, openapi/infranest-organizations-api-openapi.yml,\n  openapi/infranest-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access\
  \ execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 360\n  by_action_class:\n    connected: 258\n    acting: 102\n  by_consequence:\n    read: 258\n    safety-critical: 15\n    write: 84\n    physical: 3\n  human_in_the_loop_required: 15\noperations:\n- path: /api/organizations/{organization_id}/audit-logs\n  method: get\n  operationId: getApiOrganizationsOrganization_idAuditLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/audit-logs/export\n  method: get\n  operationId: getApiOrganizationsOrganization_idAuditLogsExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /api/auth/logout\n  method: post\n  operationId: postApiAuthLogout\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/auth/me\n  method: get\n  operationId: getApiAuthMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/automations\n  method: get\n  operationId: getApiOrganizationsOrganization_idAutomations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/automations/{automationRule_id}\n  method: get\n  operationId:\
  \ getApiOrganizationsOrganization_idAutomationsAutomationRule_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/automations/{automationRule_id}/runs\n  method: get\n  operationId: runHistorymostRecentFirstEachWithItsPerStepResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/automation-connections\n  method: get\n  operationId: theOrgsConnectionsnoSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/automation-connections/{automationConnection_id}/incident-reports\n  method: get\n  operationId: theSectionsSettingsThePlacesAReportCanGoAndTheLastTestPage\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/automation-connections/{automationConnection_id}/incident-reports/targets\n  method: get\n  operationId: thePlacesAReportCanGoForTheWriteAPostmortemStepsPickerdatavalueLabelLikeEveryBuilderLookupWithTheReasonWhenTheToolWouldNotAnswerAlsoThePublishTheIncidentReviewSteps5839AConnectionThatPublishesReviewsWithoutWritingPostmortemsConfluenceThroughJirasALinearProjectListsThePlacesAReviewCanGoAndSayspermissionWhileTheExtraGrantItNeedsIsMissing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/automation-connections/{automationConnection_id}/remembered-settings\n  method: get\n  operationId: gETAutomationConnectionsconnectionrememberedSettingsTheSwitchesThisAccountHadWhenItWasLastDisconnected5825StillWithinTheir30DaysThatThisConnectionDoesNotAlreadyHaveOnReadOnTheJustConnectedScreenToOfferThemBack\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/automation-connections/{automationConnection_id}/other-product\n  method: get\n  operationId: gETAutomationConnectionsconnectionotherProductfromtileTheSitesOtherProductOfferedOnceOnTheJustConnectedScreen5846AllowConfluenceAfterAJiraConnectTurnOnIssuesForIncidentsAfterAConfluenceOneOrSayConfluenceIsReadyfromIsTheTileThePersonConnectedFromOurRowsOnly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/subscription\n  method: get\n  operationId: getApiOrganizationsOrganization_idSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/subscription/impact\n\
  \  method: get\n  operationId: gETsubscriptionimpactWhatAPlanChangeWouldLockRefuseOrTurnOffBeforeItIsConfirmed3585\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/subscription/addons\n  method: get\n  operationId: gETsubscriptionaddonsPublicAddOnsWithPrices+WhichAreActiveForThisOrg177\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/subscription/insights\n  method: get\n  operationId: gETsubscriptioninsightsWhatThePlanPageKnowsAboutThisWorkspace55615562TheMonthsReceiptEvidenceFromItsOwnHistoryWhatEachPlanWouldMeanForWhatItHasAGrowthForecastAndWhatItsTeamAskedForReadOnlyTenMinutesPerWorkspaceAndLanguageBecauseTheReceiptIsAMonthOfRecap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/invoices\n  method: get\n  operationId: gETinvoicesTheOrgsInvoicesbackfilledFromStripeSoHistoryShows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/credit-notes\n  method: get\n  operationId: gETcreditNotesTheReversingHalfOfTheOrgsBillingHistory642\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/account-credit\n  method: get\n  operationId: gETaccountCreditMoneyWeOweThemPerCurrency662\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/certificates/fixes/domains\n\
  \  method: get\n  operationId: gETcertificatesfixesdomainsTheNamesdomainNotListedSuggestsWhereEachIsRegisteredThePlansRoom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/certificates\n  method: get\n  operationId: getApiOrganizationsOrganization_idCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/certificates/coverage\n  method: get\n  operationId: coverageDetection183TheInverseOfTheInventoryForEveryOrgDomainWhetherAValidCertificateIsKnownForItSurfacesTheGapswhichOfMyDomainsAreUnprotectedUntrackedThatTheInventoryListAloneCantShow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/certificates/findings\n\
  \  method: get\n  operationId: gETorganizationsorgcertificatesfindings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/certificates/overview\n  method: get\n  operationId: gETorganizationsorgcertificatesoverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/certificates/owner\n  method: post\n  operationId: giveCertificatesAnOwnerOneMemberForAllOfThem3928AssignOwnersOnTheRecommendation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{organization_id}/certificates/fixes/monitors\n\
  \  method: get\n  operationId: gETcertificatesfixesmonitorsTheChecklistAddressesTheMonitorEachGetsThePlansRoom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/certificates/fixes/done\n  method: get\n  operationId: gETcertificatesfixesdoneAlreadyDoneForYouForTheCertificateFixes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/certificates/{sslCertificate_id}\n  method: get\n  operationId: getApiOrganizationsOrganization_idCertificatesSslCertificate_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/certificates/{sslCertificate_id}\n  method: patch\n  operationId:\
  \ patchApiOrganizationsOrganization_idCertificatesSslCertificate_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{organization_id}/certificates/{sslCertificate_id}/bundle\n  method: get\n  operationId: gETorganizationsorgcertificatescertbundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/certificates/{sslCertificate_id}/timeline\n  method: get\n  operationId: perCertificateEventTimeline216TheLifecycleHistoryOfAlogicalCertificateAssembledFromWhatsAlreadyPersistedThesupersededByIdRenewalLineageissuedRenewedExpiredPlusEverycertificateAuditLogEntryAcrossTheLineageaddedscannedrotationweakdismissed\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/certificates/{sslCertificate_id}/pricing\n  method: put\n  operationId: setorClearAManualYearlyPrice276P2cCertsAreAStandaloneCostObjectBilledAnnuallyNoCertificateSourceExposesAPriceSoItsAlwaysUserEntered\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{organization_id}/certificates/{sslCertificate_id}/dismiss\n  method: post\n  operationId: postApiOrganizationsOrganization_idCertificatesSslCertificate_idDismiss\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{organization_id}/certificates/{sslCertificate_id}/caa-fix\n  method: get\n  operationId: gETcertificatescertcaaFixExactlyTheRecordPOSTWouldWriteAndWhere\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/provider-credentials\n  method: get\n  operationId: getApiOrganizationsOrganization_idProviderCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/provider-credentials/health\n  method: get\n  operationId: lightweightHealthSummaryForTheNavBadgeHowManyEnabledIntegrationsAreCurrentlyDegradeddown24HFailureRateGETproviderCredentialshealth\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/provider-credentials/{providerCredential_id}\n  method: get\n  operationId: gETproviderCredentialASingleAccountForItsDetailPage483Phase3Counts+Health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-overview\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-savings\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudSavings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/right-sizing\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idRightSizing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/quiet-hours\n  method: get\n  operationId: getApiOrganizationsOrganization_idQuietHours\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/scheduled-actions\n  method: get\n  operationId: getApiOrganizationsOrganization_idScheduledActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/server-operations/{serverOperation_id}\n\
  \  method: get\n  operationId: oneOperationAndItsStepsForTheProgressCardWhileItRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers\n  method: get\n  operationId: listServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}\n  method: put\n  operationId: putApiOrganizationsOrganization_idCloudServersCloudServer_id\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/untrack\n  method: post\n  operationId: stopTrackingThisServerLeaveItRunningAtTheProviderStopListingItHere600\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/address-references\n  method: get\n  operationId: whatElseInInfraNestStillNamesThisServersAddress1673\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/pricing\n  method: put\n  operationId: setAManualMonthlyPrice276P2FlagsThePriceAsManualSoProviderSyncStopsOverwritingIt\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/reset-pricing\n  method: post\n  operationId: resetAManualPriceBackToTheProvidersLastSyncednetPrice\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/backup-pricing\n  method: put\n  operationId: overrideTheBackupsLine276StoredNETnullClearsItBackToTheProvidersPriceHetznersComputedRuleIndependentOfTheBasePriceSoOverridingBackupsNeverFlipsTheBaseToManual\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/metrics\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/agent-sent\n\
  \  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idAgentSent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/workloads\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idWorkloads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/workload-change\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idWorkloadChange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/day\n\
  \  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/coming-up\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idComingUp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/events\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/unusual\n  method: get\n\
  \  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idUnusual\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/alert-rule-evidence\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idAlertRuleEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/reboots\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idReboots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/ports\n  method:\
  \ get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idPorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/new-ports\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idNewPorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/role\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idRole\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/reboot-plan\n  method: get\n  operationId:\
  \ whatASafeRebootOfThisServerWouldDoWhichLoadBalancerItLeavesWhoCarriesTheTrafficMeanwhileAndAtAboutWhatCPUWhichFallbackAppliesAndWhichOtherServersAreWaitingForARebootTooWithTheProviderItGoesThroughTheMonitorsItWaitsForAndWhyItIsWaitingForTheDialogsWords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/operations\n  method: get\n  operationId: theOperationsOnThisServerThatAreRunningOrFinishedInTheLastWeekNewestFirst\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/snapshot-first\n  method: get\n  operationId: whetherASnapshotCanBeTakenBeforeARebuildResizeOrDeleteOfThisServerWhyNotAndWhatKeepingItCostsAMonthPlusWhetherTheOrganizationTakesOneBeforeEveryRiskyActionAnyway\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/resize-options\n  method: get\n  operationId: whatAResizeOfThisServerWouldBeItsSizeNowEverySizeTheProviderOffersItWithTheMonthlyPriceAndTheDifferenceWhetherEachOnesDiskIsLargerandWhetherASmallerDiskRulesASizeOutADiskNeverShrinksAndTheProvidersRulesOffFirstTheDiskAChoiceOrNotUpgradesOnly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/provider-actions\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idProviderActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/firewall\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idFirewall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/backups\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idBackups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/addons\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idAddons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/images\n\
  \  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{cloudServer_id}/isos\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudServersCloudServer_idIsos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-servers/{serverId}/retrack\n  method: post\n  operationId: trackItAgainTheRowNeverLeftSoItsMetricsTagsCostsAndAlertRulesComeBackWithIt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/organizations/{organization_id}/cloud-volumes\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudVolumes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-volumes/{cloudVolume_id}\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudVolumesCloudVolume_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-firewalls\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudFirewalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-firewalls/{cloudFirewall_id}\n\
  \  method: get\n  operationId: getApiOrganizationsOrganization_idCloudFirewallsCloudFirewall_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-firewalls/{cloudFirewall_id}/drift\n  method: get\n  operationId: driftCheck420CompareTheRulesInfraNestHasStoredAgainstTheProvidersLiveRulessomeoneMayHaveEditedTheFirewallDirectlyInTheProviderConsoleReadOnlyNeverWrites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/firewall-templates\n  method: get\n  operationId: listAllTemplatesBuiltInsFirstThenOrgCustomTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/firewall-templates/{templateKey}/preview/{cloudFirewall_id}\n\
  \  method: get\n  operationId: previewApplyingATemplateToAFirewallTheResultingRules+TheCurrentRuleCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-load-balancers\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudLoadBalancers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-load-balancers/{cloudLoadBalancer_id}\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudLoadBalancersCloudLoadBalancer_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-primary-ips\n  method: get\n  operationId: everyAddressThisOrganizationHoldsFromWhicheverOfTheTwoSourcesCanSeeIt846\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-networks\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudNetworks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-networks/{cloudNetwork_id}\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudNetworksCloudNetwork_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-snapshots\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cloud-snapshots/{cloudSnapshot_id}\n  method: get\n  operationId: getApiOrganizationsOrganization_idCloudSnapshotsCloudSnapshot_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cost-items\n  method: get\n  operationId: getApiOrganizationsOrganization_idCostItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_id}/cost-items\n  method: post\n  operationId: postApiOrganizationsOrganization_idCostItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (129 KB total) ---\n# Full source: https://artifacts.apis.io/infranest/agentic-access/infranest-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/infranest/agentic-access/infranest-agentic-access.yml
summary_line: 360 operations · 102 acting · 15 human-in-the-loop
tags:
- Company
- Infrastructure
- DNS
- Monitoring
- SSL
- Cloud
---
