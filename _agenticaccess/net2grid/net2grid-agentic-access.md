---
acting_count: 61
action_class_counts:
  acting: 61
  connected: 80
api_specs:
- filename: net2grid-account-api-openapi.yml
  format: yaml
  label: Net2grid Account API
  slug: net2grid-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-account-api-openapi.yml
- filename: net2grid-account-status-api-openapi.yml
  format: yaml
  label: Net2grid Account Status API
  slug: net2grid-account-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-account-status-api-openapi.yml
- filename: net2grid-authentication-api-openapi.yml
  format: yaml
  label: Net2grid Authentication API
  slug: net2grid-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-authentication-api-openapi.yml
- filename: net2grid-billing-api-openapi.yml
  format: yaml
  label: Net2grid Billing API
  slug: net2grid-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-billing-api-openapi.yml
- filename: net2grid-deprecated-api-openapi.yml
  format: yaml
  label: Net2grid Deprecated API
  slug: net2grid-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-deprecated-api-openapi.yml
- filename: net2grid-device-management-api-openapi.yml
  format: yaml
  label: Net2grid Device Management API
  slug: net2grid-device-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-device-management-api-openapi.yml
- filename: net2grid-edge-analytics-and-alerts-api-openapi.yml
  format: yaml
  label: Net2grid Edge Analytics and Alerts API
  slug: net2grid-edge-analytics-and-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-edge-analytics-and-alerts-api-openapi.yml
- filename: net2grid-energy-insights-api-openapi.yml
  format: yaml
  label: Net2grid Energy Insights API
  slug: net2grid-energy-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-energy-insights-api-openapi.yml
- filename: net2grid-energy-measurements-api-openapi.yml
  format: yaml
  label: Net2grid Energy Measurements API
  slug: net2grid-energy-measurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-energy-measurements-api-openapi.yml
- filename: net2grid-installation-profile-api-openapi.yml
  format: yaml
  label: Net2grid Installation Profile API
  slug: net2grid-installation-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-installation-profile-api-openapi.yml
- filename: net2grid-installations-api-openapi.yml
  format: yaml
  label: Net2grid Installations API
  slug: net2grid-installations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-installations-api-openapi.yml
- filename: net2grid-nilm-disaggregation-api-openapi.yml
  format: yaml
  label: Net2grid NILM - Disaggregation API
  slug: net2grid-nilm-disaggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-nilm-disaggregation-api-openapi.yml
- filename: net2grid-notifications-api-openapi.yml
  format: yaml
  label: Net2grid Notifications API
  slug: net2grid-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-notifications-api-openapi.yml
- filename: net2grid-recommendations-api-openapi.yml
  format: yaml
  label: Net2grid Recommendations API
  slug: net2grid-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-recommendations-api-openapi.yml
- filename: net2grid-registration-api-openapi.yml
  format: yaml
  label: Net2grid Registration API
  slug: net2grid-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-registration-api-openapi.yml
- filename: net2grid-token-api-openapi.yml
  format: yaml
  label: Net2grid Token API
  slug: net2grid-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/net2grid/openapi/net2grid-token-api-openapi.yml
consequence_counts:
  physical: 1
  read: 80
  safety-critical: 6
  write: 54
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Net2grid Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/mfa/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v2/notification/channel/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/notification/dispatch
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v2/notification/stop-repetitive-alarm
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v2/push/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v2/registration/resetpassword/{verificationAttribute}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/registration/provision
operation_count: 141
overview: 'Net2grid exposes 141 API operations that an AI agent could call, of which 61 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 80 read, 54 write, 1 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Net2grid
provider_slug: net2grid
slug: net2grid-agentic-access
source_filename: net2grid-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/net2grid-account-management-api-openapi.yml, openapi/net2grid-customer-engagement-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 141\n  by_action_class:\n    acting: 61\n    connected: 80\n  by_consequence:\n    write: 54\n    read: 80\n    safety-critical: 6\n    physical: 1\n  human_in_the_loop_required: 6\noperations:\n- path: /account\n  method: post\n  operationId: postAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{account_id}\n\
  \  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/{account_id}\n  method: delete\n  operationId: deleteAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{account_id}/customer-info\n  method: put\n  operationId: putAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{account_id}/installation\n  method: post\n  operationId: postInstallation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{account_id}/installation/{installation_id}\n  method: get\n  operationId: getInstallation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/{account_id}/installation/{installation_id}\n  method: put\n  operationId: putInstallation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{account_id}/installation/{installation_id}\n  method: delete\n\
  \  operationId: deleteInstallation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{account_id}/installation/{installation_id}/billing-info\n  method: put\n  operationId: putBillingInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{account_id}/installation/{installation_id}/current-billing-info\n  method: get\n  operationId: getBillingInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token\n\
  \  method: post\n  operationId: postToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appliances/categories/mapping\n  method: get\n  operationId: v2getApplianceCategoriesMapping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/appliances/definitions\n  method: get\n  operationId: v2getApplianceDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bill/{energyType}/prediction\n  method: get\n  operationId: v2getBillPrediction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/billing/budget-definition\n  method: get\n  operationId: v2getBudgetDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/billing/budget-definition\n  method: post\n  operationId: v2postBudgetDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/billing/tariff-definition\n  method: get\n  operationId: v2getTariffDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/billing/tariff-definition\n  method: post\n  operationId: v2postTariffDefinition\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/capacity-peak/electricity/mains/{year}/{month}\n  method: get\n  operationId: v2/getMonthlyCapacityPeak\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/capacitypeaks/config\n  method: get\n  operationId: v2/getCapacityPeakConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/capacitypeaks/config\n  method: put\n  operationId: v2/putCapacityPeakConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/configuration\n  method: get\n  operationId: v2getConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/configuration\n  method: post\n  operationId: v2postConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/configuration/dashboard\n  method: get\n  operationId: v2getDashboardConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/configuration/dashboard\n  method: post\n  operationId:\
  \ v2postConfigurationDashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/consumption/electricity/alwayson/breakdown/{year}/{month}\n  method: get\n  operationId: v2/getMonthlyAlwaysOnBreakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/consumption/{energyType}/appliances/{periodType}/{periodValue1}/{periodValue2}\n  method: get\n  operationId: v2getConsumptionAppliances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/consumption/{energyType}/compare/{periodType}\n  method: get\n  operationId: v2getCompareConsumptionPeriod\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/consumption/{energyType}/daily\n  method: get\n  operationId: v2getDailyConsumption\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/customer/service-type\n  method: get\n  operationId: v2getCustomerServiceType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/datahub/mandate\n  method: get\n  operationId: v2getDataHubMandate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/datahub/mandate\n  method: post\n  operationId: v2postDataHubMandate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/datahub/subscription\n  method: get\n  operationId: v2getDatahubName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/debug/details-user\n  method: get\n  operationId: getDebugDetailsUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/debug/is-admin\n  method: get\n  operationId: getDebugIsAdmin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/disaggregation/forecast\n  method: get\n  operationId: v2getDisaggregationForecast\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/disaggregation/history/{year}/{month}\n  method: get\n  operationId: v2getMonthlyDisaggregationWithBudgetForHistoricMonth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/disaggregation/year/{year}/month/{month}\n  method: get\n  operationId: v2/getMonthlyDisaggregation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/disaggregation/year/{year}/week/{week}\n  method: get\n  operationId: v2/getWeeklyDisaggregation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/disaggregation/{year}/{month}\n  method: get\n  operationId: v2/getMonthlyDisaggregation2\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/discovery\n  method: get\n  operationId: v2getDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/energy-measurements/{metricType}/{feedType}/months/{startMonth}/{endMonth}\n  method: get\n  operationId: v2getEnergyMeasurementsMonths\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/energy-measurements/{metricType}/{feedType}/weeks/{year}/{quarter}\n  method: get\n  operationId: v2getEnergyMeasurementsWeeks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/energy-measurements/{metricType}/{feedType}/{interval}/{startDate}/{endDate}\n\
  \  method: get\n  operationId: v2getEnergyMeasurementsDaysHours\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/events/daily/{year}/{month}/{day}\n  method: get\n  operationId: v2getApplianceEventsForDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/events/hourly/{year}/{month}/{day}/{hour}\n  method: get\n  operationId: v2getApplianceEventsForHour\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/events/summary/{startDate}/{endDate}\n  method: get\n  operationId: v2getApplianceEventsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/export\n  method:\
  \ get\n  operationId: v2getExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/feedin/{energyType}/compare/{periodType}\n  method: get\n  operationId: v2getCompareFeedinPeriod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/feedin/{energyType}/daily\n  method: get\n  operationId: v2getFeedinDaily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/feedin/{energyType}/{periodType}/{startDate}/{endDate}\n  method: get\n  operationId: v2getFeedinForPeriod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/feedtype\n  method: get\n  operationId: v2getFeedtype\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/homestate/config\n  method: get\n  operationId: v2getHomestateConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/homestate/current\n  method: get\n  operationId: v2getHomestateCurrent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/initialisation\n  method: get\n  operationId: v2getInitialization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/insights/year/{year}/month/{month}\n  method: get\n  operationId: v2/getMonthlyInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/insights/year/{year}/week/{week}\n  method: get\n  operationId: v2/getWeeklyInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/insights/{year}/{month}\n  method: get\n  operationId: v2/getMonthlyInsights2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/installation/{externalInstallationId}/label\n  method: put\n  operationId: v2putLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/installation/{externalInstallationId}/primary-installation\n\
  \  method: put\n  operationId: v2putPrimaryInstallation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/installations\n  method: get\n  operationId: v2getInstallations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/instantaneous\n  method: get\n  operationId: v2getInstantaneousDemand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/instantaneous/appliances\n  method: get\n  operationId: v2/getInstantaneousDemandAndAppliances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/instantaneous/phases/{startDate}/{endDate}\n  method: get\n  operationId: v2getTotalAndPhaseIDDForPeriod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/instantaneous/power/{startDate}/{endDate}/{interval}/{max}\n  method: get\n  operationId: v2getInstantaneousPower\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/lan/token\n  method: get\n  operationId: v2getLanToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/messages\n  method: get\n  operationId: v2/getInboxMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v2/meter/connect\n  method: put\n  operationId: v2putMeterConnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/meter/info\n  method: get\n  operationId: v2getMeterInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/meter/status\n  method: get\n  operationId: v2getMeterStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/meterreader/commission\n  method: put\n  operationId: v2putmeterreadercommission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/meterreader/status\n  method: get\n  operationId: v2getMeterReaderStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/metric/range/{energyType}/{phase}/{metricType}\n  method: get\n  operationId: v2getFirstLastValues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/mfa/disable\n  method: post\n  operationId: v2postMFADisable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /v2/mfa/enable\n  method: post\n  operationId: v2postMFAEnable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/mfa/status\n  method: get\n  operationId: v2getMFAStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/mfa/token\n  method: post\n  operationId: v2getMFAToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/mfa/verify-software-token\n  method: post\n\
  \  operationId: v2postMFAVerifyToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/migrate/user\n  method: post\n  operationId: v2postMigrateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/nilm/retraining\n  method: post\n  operationId: v2postNilmRetraining\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/nilm/status\n  method: get\n  operationId: v2getNILMStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/notification/bill_prediction\n  method: put\n  operationId: v2/putNotificationBillPrediction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/notification/bill_prediction/{energy_type}\n  method: get\n  operationId: v2/getNotificationBillPrediction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/notification/channel/disable\n  method: put\n  operationId: v2/putNotificationChannelDisable\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/notification/channel/enable\n  method: put\n  operationId: v2/putNotificationChannelEnable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/notification/channel/mute_topic\n  method: put\n  operationId: v2/putNotificationTopicMute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v2/notification/channel/status/{channelType}\n  method: get\n  operationId: v2/getNotificationChannelStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/notification/channel/unmute_topic\n  method: put\n  operationId: v2/putNotificationTopicUnmute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/notification/dispatch\n  method: post\n  operationId: v2/postTestNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/notification/push\n  method: post\n  operationId: v2postNotificationPush\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/notification/push/check/{device_id}/{channel}\n  method: get\n  operationId: getPushNotificationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/notification/stop-repetitive-alarm\n  method: put\n  operationId: v2/putNotificationStopRepetitiveAlarm\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/notification/{inboxNotificationId}/delete\n  method: delete\n  operationId: v2/deleteInboxMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/notification/{inboxNotificationId}/read\n  method: put\n  operationId: v2/putInboxMessagesRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/notification/{inboxNotificationId}/unread\n  method:\
  \ put\n  operationId: v2/putInboxMessagesUnread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/opticalsmartbridge/status\n  method: get\n  operationId: v2getOpticalSmartbridgeStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/optin/{operationCode}\n  method: get\n  operationId: v2getOptinOperationCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/optin/{operationCode}\n  method: put\n  operationId: v2putOptinOperationCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/plug/relay\n  method: get\n  operationId: v2getPlugRelay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/plug/relay\n  method: put\n  operationId: v2putPlugRelay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/power-thresholds/config\n  method: get\n  operationId: v2/getPowerThresholdsConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/power-thresholds/config\n\
  \  method: put\n  operationId: v2/putPowerThresholdsConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/primary-installation\n  method: get\n  operationId: v2getPrimaryInstallation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/profile\n  method: get\n  operationId: v2getTariffAndBudgetProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/profile\n  method: post\n  operationId: v2postTariffAndBudgetProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/profile/attributes\n  method: get\n  operationId: v2/getInstallationProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/profile/attributes\n  method: post\n  operationId: v2/postInstallationProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/profile/attributes\n  method: delete\n  operationId: v2/deleteInstallationProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/profile/complete\n  method: get\n  operationId: v2getProfileComplete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/profile/properties\n  method: get\n  operationId: v2getProfileProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/push/check/{device_id}\n  method: get\n  operationId: getPushCheckDeviceId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/push/disable\n  method: put\n  operationId: v2/putPushDisable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/push/enable\n  method: put\n  operationId: v2/putPushEnable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/recommendations\n  method: get\n  operationId: v2getRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (40 KB total) ---\n# Full source: https://artifacts.apis.io/net2grid/agentic-access/net2grid-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/net2grid/agentic-access/net2grid-agentic-access.yml
summary_line: 141 operations · 61 acting · 6 human-in-the-loop
tags:
- Energy analytics
- Software-as-a-Service
- Grid Planning
- Customer Engagement
---
