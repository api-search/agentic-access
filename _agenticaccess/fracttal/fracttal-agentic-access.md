---
acting_count: 77
action_class_counts:
  acting: 77
  connected: 62
api_specs:
- filename: fracttal-activos-api-openapi.yml
  format: yaml
  label: Fracttal Activos API
  slug: fracttal-activos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-activos-api-openapi.yml
- filename: fracttal-almacenes-api-openapi.yml
  format: yaml
  label: Fracttal Almacenes API
  slug: fracttal-almacenes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-almacenes-api-openapi.yml
- filename: fracttal-compania-api-openapi.yml
  format: yaml
  label: Fracttal Compañía API
  slug: fracttal-compania-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-compania-api-openapi.yml
- filename: fracttal-estadistica-de-ejecucion-de-un-dag-api-openapi.yml
  format: yaml
  label: Fracttal Estadistica De Ejecucion De Un Dag API
  slug: fracttal-estadistica-de-ejecucion-de-un-dag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-estadistica-de-ejecucion-de-un-dag-api-openapi.yml
- filename: fracttal-medidores-api-openapi.yml
  format: yaml
  label: Fracttal Medidores API
  slug: fracttal-medidores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-medidores-api-openapi.yml
- filename: fracttal-new-endpoint-1-api-openapi.yml
  format: yaml
  label: Fracttal New Endpoint 1 API
  slug: fracttal-new-endpoint-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-new-endpoint-1-api-openapi.yml
- filename: fracttal-ordenes-de-trabajo-api-openapi.yml
  format: yaml
  label: Fracttal Órdenes de trabajo API
  slug: fracttal-ordenes-de-trabajo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-ordenes-de-trabajo-api-openapi.yml
- filename: fracttal-presupuesto-api-openapi.yml
  format: yaml
  label: Fracttal Presupuesto API
  slug: fracttal-presupuesto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-presupuesto-api-openapi.yml
- filename: fracttal-recursos-humanos-api-openapi.yml
  format: yaml
  label: Fracttal Recursos humanos API
  slug: fracttal-recursos-humanos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-recursos-humanos-api-openapi.yml
- filename: fracttal-solicitudes-de-material-api-openapi.yml
  format: yaml
  label: Fracttal Solicitudes de material API
  slug: fracttal-solicitudes-de-material-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-solicitudes-de-material-api-openapi.yml
- filename: fracttal-solicitudes-de-trabajo-api-openapi.yml
  format: yaml
  label: Fracttal Solicitudes de trabajo API
  slug: fracttal-solicitudes-de-trabajo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-solicitudes-de-trabajo-api-openapi.yml
- filename: fracttal-tareas-api-openapi.yml
  format: yaml
  label: Fracttal Tareas API
  slug: fracttal-tareas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-tareas-api-openapi.yml
- filename: fracttal-terceros-api-openapi.yml
  format: yaml
  label: Fracttal Terceros API
  slug: fracttal-terceros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-terceros-api-openapi.yml
- filename: fracttal-transversal-api-openapi.yml
  format: yaml
  label: Fracttal Transversal API
  slug: fracttal-transversal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-transversal-api-openapi.yml
consequence_counts:
  physical: 12
  read: 62
  write: 65
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fracttal Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /outputs_orders_movements/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /warehouse_purchase_orders/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /work_order_annotation/{folio}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /work_order_cancel/{folio}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /work_order_change_status/{wo_folio}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /work_orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /work_orders/{wo_folio}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /work_orders_labels
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /work_orders_labels/{folio}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /work_orders_subtasks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /work_orders_tasks/{id_work_order_task}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /work_orders_tasks_files
operation_count: 139
overview: 'Fracttal exposes 139 API operations that an AI agent could call, of which 77 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 62 read, 65 write, and 12 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fracttal
provider_slug: fracttal
slug: fracttal-agentic-access
source_filename: fracttal-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/fracttal-actualizar-anotaciones-de-una-ot-api-openapi.yml, openapi/fracttal-actualizar-anotaciones-de-una-tarea-pendiente-api-openapi.yml,\n  openapi/fracttal-actualizar-clasificacion-1-de-almacenes-api-openapi.yml, openapi/fracttal-actualizar-datos-de-una-solicitud-de-trabajo-api-openapi.yml,\n  openapi/fracttal-actualizar-el-estado-de-una-ot-api-openapi.yml, openapi/fracttal-actualizar-el-id-externo-de-un-movimiento-de-entrada-api-openapi.yml,\n  openapi/fracttal-actualizar-el-responsable-de-una-ot-api-openapi.yml, openapi/fracttal-actualizar-el-valor-de-una-subtarea-de-una-ot-api-openapi.yml,\n  openapi/fracttal-actualizar-la-anotacion-de-una-solicitud-de-trabajo-api-openapi.yml, openapi/fracttal-actualizar-la-cantidad-entregada-de-un-recurso-de-inventario-api-openapi.yml,\n  openapi/fracttal-actualizar-la-cantidad-real-usada-de-un-recurso-de-inventario-api-openapi.yml,\n  openapi/fracttal-actualizar-la-nota-de-un-movimiento-de-entrada-api-openapi.yml,\
  \ openapi/fracttal-actualizar-la-nota-de-un-movimiento-de-salida-api-openapi.yml,\n  openapi/fracttal-actualizar-la-nota-de-una-ot-api-openapi.yml, openapi/fracttal-actualizar-las-etiquetas-de-una-ot-api-openapi.yml,\n  openapi/fracttal-actualizar-un-contacto-de-un-tercero-api-openapi.yml, openapi/fracttal-actualizar-un-medidor-api-openapi.yml,\n  openapi/fracttal-actualizar-un-recurso-dentro-de-una-ot-api-openapi.yml, openapi/fracttal-actualizar-un-recurso-humano-api-openapi.yml,\n  openapi/fracttal-actualizar-una-tarea-dentro-de-una-ot-api-openapi.yml, openapi/fracttal-actualizar-valor-hora-ordinaria-api-openapi.yml,\n  openapi/fracttal-actualizar-valores-en-campos-personalizados-de-los-activos-api-openapi.yml,\n  openapi/fracttal-ajustar-el-inventario-de-un-activo-en-un-almac-n-api-openapi.yml, openapi/fracttal-aprobar-o-cancelar-un-presupuesto-api-openapi.yml,\n  openapi/fracttal-asociar-activo-a-un-plan-de-tareas-api-openapi.yml, openapi/fracttal-asociar-activos-equivalentes-api-openapi.yml,\n\
  \  openapi/fracttal-asociar-adjuntos-a-una-solicitud-de-trabajo-api-openapi.yml, openapi/fracttal-asociar-tercero-a-un-activo-api-openapi.yml,\n  openapi/fracttal-cancelar-una-ot-api-openapi.yml, openapi/fracttal-consulta-de-recursos-humanos-api-openapi.yml,\n  openapi/fracttal-consulta-de-terceros-api-openapi.yml, openapi/fracttal-consultar-activadores-de-las-tareas-api-openapi.yml,\n  openapi/fracttal-consultar-activos-asociados-a-un-plan-de-tareas-api-openapi.yml, openapi/fracttal-consultar-activos-de-una-ot-api-openapi.yml,\n  openapi/fracttal-consultar-activos-equivalentes-api-openapi.yml, openapi/fracttal-consultar-adjuntos-de-las-tareas-de-un-plan-de-tareas-api-openapi.yml,\n  openapi/fracttal-consultar-adjuntos-de-solicitudes-de-trabajo-api-openapi.yml, openapi/fracttal-consultar-archivos-adjuntos-de-una-ot-api-openapi.yml,\n  openapi/fracttal-consultar-cambios-de-estado-de-las-solicitudes-de-trabajo-api-openapi.yml,\n  openapi/fracttal-consultar-campos-personalizados-de-los-activos-api-openapi.yml,\
  \ openapi/fracttal-consultar-campos-personalizados-de-los-recursos-humanos-api-openapi.yml,\n  openapi/fracttal-consultar-causas-de-reprogramacion-api-openapi.yml, openapi/fracttal-consultar-centros-de-costo-api-openapi.yml,\n  openapi/fracttal-consultar-contactos-de-los-terceros-api-openapi.yml, openapi/fracttal-consultar-cuentas-de-usuarios-api-openapi.yml,\n  openapi/fracttal-consultar-detalle-de-los-planes-de-tareas-api-openapi.yml, openapi/fracttal-consultar-detalle-de-tareas-y-subtareas-de-una-ot-api-openapi.yml,\n  openapi/fracttal-consultar-detalles-de-movimientos-api-openapi.yml, openapi/fracttal-consultar-el-historial-fuera-de-servicio-de-los-activos-api-openapi.yml,\n  openapi/fracttal-consultar-gesti-n-documental-de-un-activo-api-openapi.yml, openapi/fracttal-consultar-historial-de-localizaciones-de-los-activos-api-openapi.yml,\n  openapi/fracttal-consultar-iteraciones-de-las-tareas-api-openapi.yml, openapi/fracttal-consultar-la-url-de-una-ot-compartida-api-openapi.yml,\n \
  \ openapi/fracttal-consultar-lecturas-de-los-medidores-de-un-activo-api-openapi.yml, openapi/fracttal-consultar-lecturas-de-medidores-con-detalle-api-openapi.yml,\n  openapi/fracttal-consultar-lecturas-de-un-medidor-api-openapi.yml, openapi/fracttal-consultar-lista-de-medidores-api-openapi.yml,\n  openapi/fracttal-consultar-log-de-transacciones-api-openapi.yml, openapi/fracttal-consultar-medidores-api-openapi.yml,\n  openapi/fracttal-consultar-medidores-con-tareas-asociadas-api-openapi.yml, openapi/fracttal-consultar-movimientos-de-entrada-api-openapi.yml,\n  openapi/fracttal-consultar-movimientos-de-salida-api-openapi.yml, openapi/fracttal-consultar-notas-y-enlaces-de-las-tareas-de-una-ot-api-openapi.yml,\n  openapi/fracttal-consultar-paros-de-activos-por-ot-api-openapi.yml, openapi/fracttal-consultar-planes-de-tareas-api-openapi.yml,\n  openapi/fracttal-consultar-presupuestos-api-openapi.yml, openapi/fracttal-consultar-rdenes-de-compra-api-openapi.yml,\n  openapi/fracttal-consultar-recursos-de-las-tareas-de-una-ot-api-openapi.yml,\
  \ openapi/fracttal-consultar-recursos-de-tipo-inventario-de-las-tareas-api-openapi.yml,\n  openapi/fracttal-consultar-recursos-tipo-humanos-de-las-tareas-api-openapi.yml, openapi/fracttal-consultar-recursos-tipo-servicio-de-las-tareas-api-openapi.yml,\n  openapi/fracttal-consultar-registros-por-fases-de-una-ejecuci-n-api-openapi.yml, openapi/fracttal-consultar-repuestos-y-suministros-de-un-activo-api-openapi.yml,\n  openapi/fracttal-consultar-requisiciones-de-material-de-una-ot-api-openapi.yml, openapi/fracttal-consultar-servicios-de-los-terceros-api-openapi.yml,\n  openapi/fracttal-consultar-solicitudes-de-material-api-openapi.yml, openapi/fracttal-consultar-solicitudes-de-trabajo-api-openapi.yml,\n  openapi/fracttal-consultar-subtareas-de-las-tareas-api-openapi.yml, openapi/fracttal-consultar-subtareas-de-una-ot-api-openapi.yml,\n  openapi/fracttal-consultar-tareas-api-openapi.yml, openapi/fracttal-consultar-tareas-asignadas-a-colaboradores-api-openapi.yml,\n  openapi/fracttal-consultar-tareas-de-rdenes-de-trabajo-api-openapi.yml,\
  \ openapi/fracttal-consultar-tareas-pendientes-api-openapi.yml,\n  openapi/fracttal-consultar-terceros-relacionados-al-activo-api-openapi.yml, openapi/fracttal-consultar-tiempos-de-ejecuci-n-de-las-tareas-en-ots-api-openapi.yml,\n  openapi/fracttal-consultar-tipos-de-servicio-api-openapi.yml, openapi/fracttal-consultar-un-activo-api-openapi.yml,\n  openapi/fracttal-consultar-una-orden-de-compra-api-openapi.yml, openapi/fracttal-consultar-valor-hora-ordinaria-api-openapi.yml,\n  openapi/fracttal-crear-contacto-asociado-a-un-tercero-api-openapi.yml, openapi/fracttal-crear-documentos-y-asociarlos-a-un-recurso-humano-api-openapi.yml,\n  openapi/fracttal-crear-elementos-del-catalogo-de-solicitudes-de-trabajo-api-openapi.yml, openapi/fracttal-crear-horarios-en-el-cat-logo-auxiliar-de-recursos-humanos-api-openapi.yml,\n  openapi/fracttal-crear-planes-de-tareas-api-openapi.yml, openapi/fracttal-crear-presupuestos-api-openapi.yml,\n  openapi/fracttal-crear-recursos-catalogados-de-tipo-recurso-humano-en-una-ot-api-openapi.yml,\n\
  \  openapi/fracttal-crear-recursos-catalogados-de-tipo-servicio-en-una-ot-api-openapi.yml, openapi/fracttal-crear-recursos-en-una-tarea-de-un-plan-de-tareas-api-openapi.yml,\n  openapi/fracttal-crear-recursos-no-catalogados-de-tipo-inventario-en-una-ot-api-openapi.yml,\n  openapi/fracttal-crear-recursos-no-catalogados-de-tipo-servicio-en-una-ot-api-openapi.yml,\n  openapi/fracttal-crear-subtareas-en-una-tarea-de-un-plan-de-tareas-api-openapi.yml, openapi/fracttal-crear-un-adjunto-en-una-tarea-de-la-ot-api-openapi.yml,\n  openapi/fracttal-crear-un-recurso-humano-api-openapi.yml, openapi/fracttal-crear-un-servicio-a-un-tercero-api-openapi.yml,\n  openapi/fracttal-crear-un-servicio-api-openapi.yml, openapi/fracttal-crear-un-tercero-api-openapi.yml,\n  openapi/fracttal-crear-una-etiqueta-de-orden-de-trabajo-api-openapi.yml, openapi/fracttal-crear-una-orden-de-compra-api-openapi.yml,\n  openapi/fracttal-crear-una-orden-de-trabajo-api-openapi.yml, openapi/fracttal-crear-una-tarea-en-un-plan-de-tareas-api-openapi.yml,\n\
  \  openapi/fracttal-crear-una-tarea-no-planificada-api-openapi.yml, openapi/fracttal-crear-una-tarea-pendiente-desde-una-solicitud-de-trabajo-api-openapi.yml,\n  openapi/fracttal-crear-una-tarea-planificada-por-evento-api-openapi.yml, openapi/fracttal-crear-valor-hora-ordinaria-api-openapi.yml,\n  openapi/fracttal-desvincular-un-activo-de-los-almacenes-api-openapi.yml, openapi/fracttal-editar-un-adjunto-de-una-solicitud-de-trabajo-api-openapi.yml,\n  openapi/fracttal-eliminar-una-tarea-pendiente-no-planificada-api-openapi.yml, openapi/fracttal-estadistica-de-ejecucion-de-un-dag-api-openapi.yml,\n  openapi/fracttal-insertar-lectura-en-un-medidor-api-openapi.yml, openapi/fracttal-linea-de-tiempor-de-ejecuciones-de-un-dag-api-openapi.yml,\n  openapi/fracttal-listar-dags-api-openapi.yml, openapi/fracttal-obtener-credenciales-de-subida-de-archivos-api-openapi.yml,\n  openapi/fracttal-reprogramar-tareas-pendientes-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts,\
  \ classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 139\n  by_action_class:\n    acting: 77\n    connected: 62\n  by_consequence:\n    physical: 12\n    write: 65\n    read: 62\n  human_in_the_loop_required: 0\noperations:\n- path: /work_order_annotation/{folio}\n  method: put\n  operationId: ordenes_trabajo_anotacion_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks_todo_annotation\n  method: put\n  operationId: tareas_pendientes_anotacion_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /warehouses_groups_1/{id}\n  method: put\n  operationId: almacenes_clasificacion_1_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /work_requests_data/{code}\n  method: put\n  operationId: solicitudes_datos_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /work_order_change_status/{wo_folio}\n\
  \  method: put\n  operationId: ordenes_trabajo_estado_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inputs_movements_annotation/{id}\n  method: put\n  operationId: almacenes_entradas_id_externo_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wo_responsible/{folio}\n  method: put\n  operationId: ordenes_trabajo_responsable_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /work_orders_subtasks\n  method: put\n  operationId: ordenes_trabajo_subtarea_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /work_requests_annotation/{id}\n  method: put\n  operationId: solicitudes_anotacion_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wo_resources_qty_delivered\n\
  \  method: put\n  operationId: ordenes_trabajo_recurso_cantidad_entregada_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wo_resources_real_qty_used\n  method: put\n  operationId: ordenes_trabajo_recurso_cantidad_real_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /warehouse_inputs_movements/{id}\n  method: put\n  operationId: almacenes_entradas_nota_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /warehouse_outputs_movements/{id}\n  method: put\n  operationId: almacenes_salidas_nota_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /work_orders/{wo_folio}\n  method: put\n  operationId: ordenes_trabajo_nota_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /work_orders_labels/{folio}\n  method: put\n\
  \  operationId: ordenes_trabajo_etiquetas_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /third_parties_contacts/{third_party_code}\n  method: put\n  operationId: terceros_contactos_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meters/{code}\n  method: put\n  operationId: medidores_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wo_resources/{id}\n  method: put\n  operationId: ordenes_trabajo_recurso_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /personnel/{code}\n  method: put\n  operationId: recursos_humanos_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /work_orders_tasks/{id_work_order_task}\n  method: put\n  operationId: ordenes_trabajo_tarea_actualizar\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hourly_rates/{id}\n  method: put\n  operationId: compania_valor_hora_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /items_custom_fields/{code}\n  method: put\n  operationId: activos_campos_personalizados_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /inventories_adjustment/{code}\n  method: put\n  operationId: almacenes_ajuste_inventario\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wo_budget/{id}\n  method: put\n  operationId: presupuesto_aprobar_cancelar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /items_associate_tasks_plan/{code}\n  method: put\n  operationId: activos_plan_tareas_asociar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /items_equivalents\n  method: post\n  operationId: activos_equivalentes_asociar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /work_requests_attachments_files/{id_request}\n  method: post\n  operationId: solicitudes_adjuntos_asociar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /items_third_party_association/{code}\n  method: put\n  operationId:\
  \ activos_tercero_asociar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /work_order_cancel/{folio}\n  method: put\n  operationId: ordenes_trabajo_cancelar\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /personnel\n  method: get\n  operationId: recursos_humanos_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /third_parties\n  method: get\n  operationId:\
  \ terceros_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /third_parties/{code}\n  method: put\n  operationId: terceros_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks_triggers\n  method: get\n  operationId: tareas_activadores_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups_tasks_list_asserts\n  method: get\n  operationId: tareas_activos_plan_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /work_orders_assets\n  method: get\n  operationId: ordenes_trabajo_activos_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items_equivalents\n  method: get\n  operationId: activos_equivalentes_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups_tasks_attachments\n  method: get\n  operationId: tareas_planes_adjuntos_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /work_requests_attachments\n  method: get\n  operationId: solicitudes_adjuntos_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /work_orders_attachments\n\
  \  method: get\n  operationId: ordenes_trabajo_archivos_adjuntos_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /work_requests_status\n  method: get\n  operationId: solicitudes_estados_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items_custom_fields\n  method: get\n  operationId: activos_campos_personalizados_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /personnel_custom_fields\n  method: get\n  operationId: recursos_humanos_campos_personalizados_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reschedule_causes\n  method:\
  \ get\n  operationId: tareas_causas_reprogramacion_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /costs_center\n  method: get\n  operationId: compania_centros_costo_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /costs_center\n  method: post\n  operationId: compania_centros_costo_crear\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /costs_center/{id}\n  method: put\n  operationId: compania_centros_costo_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /third_parties_contacts\n  method: get\n  operationId: terceros_contactos_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: get\n  operationId: compania_cuentas_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: post\n  operationId: compania_cuentas_crear\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{id}\n\
  \  method: put\n  operationId: compania_cuentas_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /groups_tasks_details\n  method: get\n  operationId: tareas_planes_detalle_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /work_orders_subtasks_details\n  method: get\n  operationId: ordenes_trabajo_subtareas_detalle_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /warehouse_details_movements\n  method: get\n  operationId: almacenes_movimientos_detalles_consultar\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items_availability\n  method: get\n  operationId: activos_fuera_servicio_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items_document_management\n  method: post\n  operationId: activos_documentos_crear\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /items_document_management/{id_attached}\n  method: put\n  operationId: activos_documentos_actualizar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /items_locations\n  method: get\n  operationId: activos_ubicaciones_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks_iterations\n  method: get\n  operationId: tareas_iteraciones_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /work_orders_shared_url\n  method: get\n  operationId: ordenes_trabajo_url_compartida_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meters_reading_items\n  method: get\n  operationId: medidores_lecturas_por_activo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /meters_reading\n  method: get\n  operationId: medidores_lecturas_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meters_reading_list\n  method: get\n  operationId: medidores_lecturas_listar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meters_list\n  method: get\n  operationId: medidores_listar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions_log\n  method: get\n  operationId: compania_log_transacciones_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meters\n  method: get\n\
  \  operationId: medidores_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meters\n  method: post\n  operationId: medidores_crear\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meters_advanced\n  method: get\n  operationId: medidores_consultar_avanzado\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /warehouse_inputs_movements\n  method: get\n  operationId: almacenes_entradas_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /warehouse_outputs_movements\n  method: get\n  operationId: almacenes_salidas_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /work_orders_tasks_files\n  method: get\n  operationId: ordenes_trabajo_notas_enlaces_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /work_orders_downtime_items_details\n  method: get\n  operationId: ordenes_trabajo_paros_activos_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups_tasks\n  method: get\n  operationId: tareas_planes_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wo_budget\n\
  \  method: get\n  operationId: presupuesto_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /warehouse_purchase_orders\n  method: get\n  operationId: almacenes_ordenes_compra_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wo_resources\n  method: get\n  operationId: ordenes_trabajo_recursos_consultar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wo_resources/{folio}\n  method: delete\n  operationId: ordenes_trabajo_recurso_eliminar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /wo_resources/{wo_folio}\n  method: post\n  operationId: ordenes_trabajo_recurso_inventario_crear\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (50 KB total) ---\n# Full source: https://artifacts.apis.io/fracttal/agentic-access/fracttal-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/fracttal/agentic-access/fracttal-agentic-access.yml
summary_line: 139 operations · 77 acting
tags:
- Company
- Maintenance
- Artificial Intelligence
- IoT
- Asset Management
---
