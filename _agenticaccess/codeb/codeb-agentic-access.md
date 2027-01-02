---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 54
api_specs:
- filename: codeb-bridge-health-api-openapi.yml
  format: yaml
  label: CodeB Bridge Health API
  slug: codeb-bridge-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-bridge-health-api-openapi.yml
- filename: codeb-chat-api-openapi.yml
  format: yaml
  label: CodeB Chat API
  slug: codeb-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-chat-api-openapi.yml
- filename: codeb-chat-email-api-openapi.yml
  format: yaml
  label: CodeB Chat Email API
  slug: codeb-chat-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-chat-email-api-openapi.yml
- filename: codeb-chat-widget-api-openapi.yml
  format: yaml
  label: CodeB Chat Widget API
  slug: codeb-chat-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-chat-widget-api-openapi.yml
- filename: codeb-csc-rqes-api-openapi.yml
  format: yaml
  label: CodeB Csc Rqes API
  slug: codeb-csc-rqes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-csc-rqes-api-openapi.yml
- filename: codeb-eu-wallet-issuer-api-openapi.yml
  format: yaml
  label: CodeB Eu Wallet Issuer API
  slug: codeb-eu-wallet-issuer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-eu-wallet-issuer-api-openapi.yml
- filename: codeb-eu-wallet-verifier-api-openapi.yml
  format: yaml
  label: CodeB Eu Wallet Verifier API
  slug: codeb-eu-wallet-verifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-eu-wallet-verifier-api-openapi.yml
- filename: codeb-lotl-api-openapi.yml
  format: yaml
  label: CodeB Lotl API
  slug: codeb-lotl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-lotl-api-openapi.yml
- filename: codeb-network-access-api-openapi.yml
  format: yaml
  label: CodeB Network Access API
  slug: codeb-network-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-network-access-api-openapi.yml
- filename: codeb-oidc-federation-api-openapi.yml
  format: yaml
  label: CodeB Oidc Federation API
  slug: codeb-oidc-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-oidc-federation-api-openapi.yml
- filename: codeb-oidc-op-api-openapi.yml
  format: yaml
  label: CodeB Oidc Op API
  slug: codeb-oidc-op-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-oidc-op-api-openapi.yml
- filename: codeb-pms-api-openapi.yml
  format: yaml
  label: CodeB Pms API
  slug: codeb-pms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-pms-api-openapi.yml
- filename: codeb-rp-cert-api-openapi.yml
  format: yaml
  label: CodeB Rp Cert API
  slug: codeb-rp-cert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-rp-cert-api-openapi.yml
- filename: codeb-signaling-api-openapi.yml
  format: yaml
  label: CodeB Signaling API
  slug: codeb-signaling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-signaling-api-openapi.yml
- filename: codeb-sip-admin-api-openapi.yml
  format: yaml
  label: CodeB Sip Admin API
  slug: codeb-sip-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-sip-admin-api-openapi.yml
- filename: codeb-v1-rest-api-openapi.yml
  format: yaml
  label: CodeB V1 Rest API
  slug: codeb-v1-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-v1-rest-api-openapi.yml
- filename: codeb-well-known-api-openapi.yml
  format: yaml
  label: CodeB Well Known API
  slug: codeb-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-well-known-api-openapi.yml
consequence_counts:
  physical: 2
  read: 54
  safety-critical: 2
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: CodeB Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /csc/rqes/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth2/v1/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /chat.ashx?op=send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /chat.ashx?op=upload
operation_count: 86
overview: 'CodeB exposes 86 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 54 read, 28 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CodeB
provider_slug: codeb
slug: codeb-agentic-access
source_filename: codeb-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/codeb-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 86\n  by_action_class:\n    acting: 32\n    connected: 54\n  by_consequence:\n    write: 28\n    read: 54\n    safety-critical: 2\n    physical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /rqes/csc/v2/info\n  method: post\n  operationId: cscRqesInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rqes/csc/v2/credentials/list\n  method: post\n  operationId: cscRqesCredentialsList\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rqes/csc/v2/credentials/info\n  method: post\n  operationId: cscRqesCredentialsInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rqes/csc/v2/signatures/signHash\n  method: post\n  operationId: cscRqesSignHash\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /csc/rqes/oauth2/pushed_authorize\n  method: post\n  operationId: cscRqesPar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /csc/rqes/oauth2/authorize\n  method: get\n  operationId: cscRqesAuthorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /csc/rqes/oauth2/token\n  method: post\n  operationId: cscRqesToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /csc/rqes/revoke\n  method: post\n\
  \  operationId: cscRqesRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /.well-known/openid-configuration\n  method: get\n  operationId: getDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/jwks.json\n  method: get\n  operationId: getJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openid-federation\n  method: get\n  operationId: getFederationEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /.well-known/eudiw-verifier-metadata\n  method: get\n  operationId: getVerifierMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openid-credential-issuer\n  method: get\n  operationId: getIssuerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openid-credential-issuer/jwks\n  method: get\n  operationId: getIssuerJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openapi.json\n  method: get\n  operationId: getOpenapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/dnt-policy.txt\n\
  \  method: get\n  operationId: getDntPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/traffic-advice\n  method: get\n  operationId: getTrafficAdvice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth2/v1/authorize\n  method: get\n  operationId: authorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth2/v1/authorize\n  method: post\n  operationId: authorizePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /oauth2/v1/token\n  method: post\n  operationId: token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth2/v1/userinfo\n  method: get\n  operationId: userinfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth2/v1/logout\n  method: get\n  operationId: endSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth2/v1/revoke\n  method: post\n  operationId: revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange:\
  \ true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /oauth2/v1/introspect\n  method: post\n  operationId: introspect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oidc.ashx?action=vp-start\n  method: get\n  operationId: vpStart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oidc.ashx?action=vp-request\n  method: get\n  operationId: vpRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oidc.ashx?action=vp-response\n  method: post\n  operationId:\
  \ vpResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oidc.ashx?action=network-config\n  method: get\n  operationId: networkConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vci.ashx?metadata\n  method: get\n  operationId: issuerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vci.ashx?jwks\n  method: get\n  operationId: issuerJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vci.ashx?token\n  method: post\n  operationId:\
  \ issuerToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vci.ashx?credential\n  method: post\n  operationId: issueCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vci.ashx?create-offer\n  method: post\n  operationId: createCredentialOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /vci.ashx?offer=<id>\n  method: get\n  operationId: getCredentialOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lotl.ashx?status\n  method: get\n  operationId: lotlStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lotl.ashx?anchors\n  method: get\n  operationId: lotlAnchors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lotl.ashx?anchor=<sha256>\n  method: get\n  operationId: lotlAnchor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lotl.ashx?refresh\n  method: post\n  operationId: lotlRefresh\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rp-cert.ashx?ca\n  method: get\n  operationId: rpCertCa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rp-cert.ashx?issue\n  method: post\n  operationId: rpCertIssue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rp-cert.ashx?list\n  method: get\n  operationId: rpCertList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /signal.ashx?room-info=<code>\n  method: get\n  operationId: signalRoomInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signal.ashx?room-create\n  method: post\n  operationId: signalRoomCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signal.ashx?invite-mint\n  method: post\n  operationId: signalInviteMint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signal.ashx?turn-creds\n\
  \  method: get\n  operationId: signalTurnCreds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signal.ashx?attest-verify&t=<jws>\n  method: get\n  operationId: signalAttestVerify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signal.ashx?whitelist=list\n  method: get\n  operationId: whitelistList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signal.ashx?whitelist=add\n  method: post\n  operationId: whitelistAdd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /signal.ashx?oidc-clients=1\n  method: get\n  operationId: oidcClientsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signal.ashx?oidc-clients-save=1\n  method: post\n  operationId: oidcClientsSave\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signal.ashx?oidc-clients-genkey=1\n  method: post\n  operationId: oidcClientsGenkey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signal.ashx?list-vp-events\n\
  \  method: get\n  operationId: listVpEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat.ashx?op=me\n  method: get\n  operationId: chatMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat.ashx?op=list-threads\n  method: get\n  operationId: chatListThreads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat.ashx?op=send\n  method: post\n  operationId: chatSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /chat.ashx?op=upload\n  method: post\n  operationId: chatUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.ashx?op=download\n  method: get\n  operationId: chatDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat-ws.ashx?ticket=<nonce>\n  method: get\n  operationId: chatWsUpgrade\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat-widget.ashx?op=probe\n  method: get\n  operationId: widgetProbe\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat-widget.ashx?op=start-session\n  method: post\n  operationId: widgetStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat-invite.ashx?op=create\n  method: post\n  operationId: inviteCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat-invite.ashx?op=verify\n  method: get\n  operationId: inviteVerify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /chat-email.ashx?op=list-threads\n  method: get\n  operationId: emailListThreads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pms.ashx?op=list-threads\n  method: get\n  operationId: pmsListThreads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pms.ashx?op=reply\n  method: post\n  operationId: pmsReply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api.ashx/v1\n  method: get\n  operationId: v1Root\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api.ashx/v1/calls\n  method: post\n  operationId: v1CreateCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api.ashx/v1/calls\n  method: get\n  operationId: v1ListCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api.ashx/v1/calls/{id}\n  method: get\n  operationId: v1GetCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api.ashx/v1/calls/{id}/hangup\n  method: post\n  operationId: v1HangupCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api.ashx/v1/numbers\n  method: get\n  operationId: v1ListNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api.ashx/v1/transcripts\n  method: get\n  operationId: v1ListTranscripts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api.ashx/v1/transcripts/{callId}\n  method: get\n  operationId: v1GetTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api.ashx/v1/inbound-routes\n  method: get\n  operationId: v1ListInboundRoutes\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api.ashx/v1/inbound-routes\n  method: post\n  operationId: v1CreateInboundRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api.ashx/v1/outbound-routes\n  method: get\n  operationId: v1ListOutboundRoutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api.ashx/v1/outbound-routes\n  method: post\n  operationId: v1CreateOutboundRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api.ashx/v1/webhooks\n  method: get\n  operationId: v1ListWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api.ashx/v1/auditlog\n  method: get\n  operationId: v1AuditLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sip-tls/health\n  method: get\n  operationId: sipTlsHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sip-ws/health\n  method: get\n  operationId: sipWsHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sfu/health\n  method: get\n  operationId:\
  \ sfuHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: sitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  operationId: robots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vci.ashx?par\n  method: post\n  operationId: issuerPar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vci.ashx?authorize\n  method: get\n  operationId: issuerAuthorize\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/codeb/agentic-access/codeb-agentic-access.yml
summary_line: 86 operations · 32 acting · 2 human-in-the-loop
tags:
- Company
- Identity
- Security
- WebRTC
- On-Premises
- MFA
---
