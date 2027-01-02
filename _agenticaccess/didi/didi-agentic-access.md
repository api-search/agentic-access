---
acting_count: 43
action_class_counts:
  acting: 43
  connected: 21
api_specs:
- filename: didi-approval-api-openapi.yml
  format: yaml
  label: Didi Approval API
  slug: didi-approval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-approval-api-openapi.yml
- filename: didi-auth-api-openapi.yml
  format: yaml
  label: Didi Auth API
  slug: didi-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-auth-api-openapi.yml
- filename: didi-auth2-api-openapi.yml
  format: yaml
  label: Didi Auth2 API
  slug: didi-auth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-auth2-api-openapi.yml
- filename: didi-bill-api-openapi.yml
  format: yaml
  label: Didi Bill API
  slug: didi-bill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-bill-api-openapi.yml
- filename: didi-budgetcenter-api-openapi.yml
  format: yaml
  label: Didi Budget Center API
  slug: didi-budgetcenter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-budgetcenter-api-openapi.yml
- filename: didi-city-api-openapi.yml
  format: yaml
  label: Didi City API
  slug: didi-city-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-city-api-openapi.yml
- filename: didi-extend-api-openapi.yml
  format: yaml
  label: Didi Extend API
  slug: didi-extend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-extend-api-openapi.yml
- filename: didi-member-api-openapi.yml
  format: yaml
  label: Didi Member API
  slug: didi-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-member-api-openapi.yml
- filename: didi-order-api-openapi.yml
  format: yaml
  label: Didi Order API
  slug: didi-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-order-api-openapi.yml
- filename: didi-rank-api-openapi.yml
  format: yaml
  label: Didi Rank API
  slug: didi-rank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-rank-api-openapi.yml
- filename: didi-regulation-api-openapi.yml
  format: yaml
  label: Didi Regulation API
  slug: didi-regulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-regulation-api-openapi.yml
- filename: didi-role-api-openapi.yml
  format: yaml
  label: Didi Role API
  slug: didi-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-role-api-openapi.yml
- filename: didi-traveler-api-openapi.yml
  format: yaml
  label: Didi Traveler API
  slug: didi-traveler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-traveler-api-openapi.yml
- filename: didi-legal-entity-api-openapi.yml
  format: yaml
  label: Didi Legal Entity API
  slug: didi-legal-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didi/openapi/didi-legal-entity-api-openapi.yml
consequence_counts:
  physical: 8
  read: 21
  write: 35
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Didi Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api-gateway/g/flight/info/estimatePrice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api-gateway/g/flight/orderDetail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api-gateway/g/hotel/orderDetail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api-gateway/g/train/orderDetail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api-gateway/g/train/transfer/queryLeftTicket
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api-gateway/train/queryLeftTicket
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /open-apis/v1/order/list
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /river/Order/detail
operation_count: 64
overview: 'Didi exposes 64 API operations that an AI agent could call, of which 43 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 35 write, and 8 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Didi
provider_slug: didi
slug: didi-agentic-access
source_filename: didi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: generated\nsource: openapi/didi-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 64\n  by_action_class:\n    acting: 43\n    connected: 21\n  by_consequence:\n    physical: 8\n    write: 35\n    read: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /api-gateway/g/flight/info/estimatePrice\n  method: post\n  operationId: Order_FlightEstimatePrice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-gateway/g/flight/orderDetail\n\
  \  method: post\n  operationId: Order_FlightOrderDetail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-gateway/g/hotel/orderDetail\n  method: post\n  operationId: Order_HotelOrderDetail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-gateway/g/train/orderDetail\n  method: post\n  operationId: Order_TrainOrderDetail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-gateway/g/train/transfer/queryLeftTicket\n  method: post\n  operationId: Order_TransferTrainTicketFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-gateway/train/queryLeftTicket\n  method: post\n  operationId: Order_TrainLeftTicketFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-apis/v1/city/list\n  method: post\n  operationId: City_ListCity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-apis/v1/order/list\n  method: post\n  operationId: Order_ListOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-apis/v1/rank/create\n  method: post\n  operationId: Rank_CreateRank\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-apis/v1/rank/del\n  method: post\n  operationId: Rank_DeleteRank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-apis/v1/rank/update\n  method: post\n  operationId: Rank_UpdateRank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-apis/v1/traveler/create\n\
  \  method: post\n  operationId: Traveler_CreateTraveler\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-apis/v1/traveler/del\n  method: post\n  operationId: Traveler_DeleteTraveler\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-apis/v1/traveler/update\n  method: post\n  operationId: Traveler_UpdateTraveler\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-apis/v1/workplace/create\n  method: post\n  operationId: City_CreateWorkplace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-apis/v1/workplace/del\n  method: post\n  operationId: City_DeleteWorkplace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-apis/v1/workplace/update\n  method: post\n  operationId: City_UpdateWorkplace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/AfterApproval/createPersonalReceipt\n  method: post\n  operationId: Approval_CreatePersonalReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/AfterApproval/getPersonalReceiptOrder\n  method: get\n  operationId: Order_GetPersonalReceiptOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Approval/cancel\n  method: post\n  operationId: Approval_DeleteApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/Approval/create\n  method: post\n  operationId: Approval_CreateApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/Approval/getOrder\n  method: get\n  operationId: Approval_ListApprovalOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Approval/pass\n  method: post\n  operationId: Approval_ApprovalPass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/Approval/update\n  method: post\n  operationId: Approval_UpdateApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/Auth/authorize\n  method: post\n  operationId: Auth_Authorize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/Auth/authorize/v2\n  method: post\n  operationId: Auth2_CreateAuth2\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/Bill/adjustBillData\n  method: post\n  operationId: Bill_BillAdjust\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/Bill/confirm\n  method: post\n  operationId: Bill_BillConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/Bill/detail\n  method: get\n\
  \  operationId: Bill_BillDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Bill/download\n  method: get\n  operationId: Bill_BillDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Bill/get\n  method: get\n  operationId: Bill_ListBill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Bill/getBillStructure\n  method: get\n  operationId: Bill_BillStructure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Bill/getNotGeneratedBillDetail\n  method: get\n  operationId: Bill_NotGenBillDetail\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Bill/summary\n  method: get\n  operationId: Bill_BillSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Bill/transactionDetail\n  method: get\n  operationId: Bill_TransactionBillDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/BudgetCenter/add\n  method: post\n  operationId: BudgetCenter_CreateBudgetCenter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/BudgetCenter/del\n  method: post\n  operationId:\
  \ BudgetCenter_DeleteBudgetCenter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/BudgetCenter/edit\n  method: post\n  operationId: BudgetCenter_UpdateBudgetCenter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/BudgetCenter/get\n  method: get\n  operationId: BudgetCenter_GetBudgetCenter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/City/get\n  method: get\n  operationId: City_ListCarCity\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/DemeterAres/AirportCity/index\n  method: post\n  operationId: City_ListAirportCity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/DemeterAres/Country/index\n  method: post\n  operationId: City_ListCountry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/DemeterAres/HotelCity/index\n  method: post\n  operationId: City_ListHotelCity\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/DemeterAres/TrainCity\n  method: post\n  operationId: City_ListTrainCity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/ExtendInfo/BatchSync\n  method: post\n  operationId: Extend_ExtendBatchSync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /river/ExtendInfo/Get\n  method: get\n  operationId: Extend_ListExtend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/ExtendInfo/Status\n  method: post\n  operationId: Extend_UpdateExtendStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/LegalEntity/add\n  method: post\n  operationId: LegalEntity_LegalEntityCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/LegalEntity/del\n  method:\
  \ post\n  operationId: LegalEntity_LegalEntityDel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/LegalEntity/edit\n  method: post\n  operationId: LegalEntity_LegalEntityUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/LegalEntity/get\n  method: get\n  operationId: LegalEntity_LegalEntityFilter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Member/del\n  method: post\n  operationId: Member_DeleteMember\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/Member/detail\n  method: get\n  operationId: Member_MemberDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Member/edit\n  method: post\n  operationId: Member_UpdateMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/Member/get\n  method: get\n  operationId: Member_ListMember\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Member/getQuota\n  method: get\n  operationId: Member_GetMemberQuota\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Member/single\n  method: post\n  operationId: Member_CreateMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/Order/detail\n  method: post\n  operationId: Order_CarOrderDetail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/Order/get\n  method: get\n  operationId: Order_GetOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/OutApproval/Status\n  method: post\n  operationId: Approval_OutApprovalStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /river/Rank/getRanks\n  method: get\n  operationId: Rank_ListRank\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Regulation/detail\n  method: get\n  operationId: Regulation_GetRegulation\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Regulation/get\n  method: get\n  operationId: Regulation_ListRegulation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /river/Role/get\n  method: get\n  operationId: Role_ListRole\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/didi/agentic-access/didi-agentic-access.yml
summary_line: 64 operations · 43 acting
tags:
- Company
- Mobility
- Ride Hailing
- Transportation
- Enterprise Travel
- Expense Management
- OAuth
- Authentication
- Autonomous Driving
- Robotaxi
- Self-Driving
---
