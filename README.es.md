# Kit de agentes de Fixor

Convierte a Claude, o a tu asistente de programación, en un experto en operar tu empresa con Fixor.

[Read in English](README.md)

El kit tiene dos partes. El servidor MCP de Fixor le da al asistente herramientas sobre tu empresa: cotizaciones, órdenes de venta, stock, órdenes de compra, despacho, devoluciones y tareas. Los skills de este repositorio le enseñan a usarlas: el orden de cada flujo, qué confirmar contigo y cuándo detenerse porque tu rol no permite un paso.

## Instalación

Necesitas una cuenta de Fixor. Cada aplicación se conecta a `https://app.fixor.ai/mcp` y abre una página de Fixor donde inicias sesión y apruebas el acceso.

### Claude en la web o Claude Desktop

1. Agrega Fixor como conector. En Claude, abre **Customize > Connectors**, elige **Add** y luego **Add custom connector**. Escribe `https://app.fixor.ai/mcp` y elige **Continue**. Como método de inicio de sesión, elige **OAuth**, luego **Your own OAuth client**, y escribe el id de cliente `fixor-claude`. Deja el secreto en blanco. Elige **Add** y luego **Connect**: se abre una página de Fixor donde inicias sesión y apruebas el acceso.

   En un plan Team o Enterprise, un propietario agrega el conector una vez en **Organization settings > Connectors**, y cada miembro lo conecta luego en **Customize > Connectors**. Si Fixor no acepta el id de cliente, pide a tu contacto en Fixor que habilite Claude.

2. Agrega los skills. Abre **Customize > Plugins**, elige **Add** y luego **Add marketplace**, escribe `fixor-ai/fixor-agent` e instala el plugin **fixor**. La página del plugin muestra un conector de Fixor propio, que es el que usa Claude Code: déjalo como está, porque el paso 1 ya conecta Fixor.

   Los skills necesitan la ejecución de código. Activa **Create and edit files** en **Settings > Capabilities**; en un plan Team o Enterprise, un propietario permite los skills para la organización.

3. Abre una conversación nueva y pregunta "¿Qué tengo pendiente hoy?".

El plugin queda guardado en tu cuenta de Claude, así que Claude Code y Cowork también lo tienen.

### Un asistente de programación

#### Claude Code

Instala el plugin, que trae los skills y el servidor:

```bash
claude plugin marketplace add fixor-ai/fixor-agent
```

```bash
claude plugin install fixor@fixor-agent
```

O instala los skills y conecta el servidor tú mismo:

```bash
npx skills add fixor-ai/fixor-agent -g
```

```bash
claude mcp add --transport http --client-id fixor-claude-code fixor https://app.fixor.ai/mcp
```

#### Gemini CLI

Instala la extensión, que trae el servidor y el skill de entrada:

```bash
gemini extensions install https://github.com/fixor-ai/fixor-agent
```

#### Otros asistentes

Instala los skills para todos los asistentes de esta computadora, en todos tus proyectos:

```bash
npx skills add fixor-ai/fixor-agent -g
```

Luego agrega el servidor `https://app.fixor.ai/mcp` en la configuración MCP del asistente y pide a tu contacto en Fixor que habilite tu asistente. Un asistente que soporta Client ID Metadata Documents de OAuth inicia sesión solo, una vez que Fixor permite su dominio. Para cualquier otro asistente, Fixor registra un cliente y te da su id.

## Antes de tu primera pregunta

- El asistente actúa como tú. Solo puede leer y cambiar lo que tu rol en Fixor permite.
- Te pregunta antes de cada cambio y te muestra lo que va a enviar.
- Puede aprobar, validar o decidir lo que tu rol te deja decidir en Fixor, cuando se lo pides. No puede decidir lo que tu rol no permite, y Fixor no le deja aprobar lo que tú hiciste o pediste, salvo que tu rol o tu organización lo permitan.

Luego pregunta, por ejemplo: "¿Qué tengo pendiente hoy?", "¿Qué cotizaciones esperan aprobación?" o "Registra la solicitud de este correo y arma una cotización."

## Skills

| Skill | Enseña |
|---|---|
| `fixor-workflow` | Las reglas de todo cambio, cómo conectarse, y qué skill cargar |
| `fixor-start` | El inicio de tu día: lo que espera por ti, y el trabajo con el que empezar |
| `fixor-sales` | Solicitudes de cotización, cotizaciones, aprobaciones, aceptaciones, órdenes de venta |
| `fixor-procurement` | Proveedores, requerimientos, solicitudes a proveedores, órdenes de compra |
| `fixor-inventory` | Stock, ingresos, transferencias, conteos, lotes, picking y empaque |
| `fixor-dispatch` | Despachos, envíos, viajes, programación, incidencias |
| `fixor-after-sales` | Casos de clientes y devoluciones |
| `fixor-tasks` | Tareas |
| `fixor-document-templates` | Cómo se ven las cotizaciones y órdenes en PDF: arma una plantilla desde tu propio ejemplo, encabezados, pies, logo |
| `fixor-masters` | Productos, clientes, empresas, almacenes y registros compartidos |
| `fixor-accounting` | La contabilidad de una empresa: configuración contable, asientos, libro mayor, balance de comprobación, monitor de contabilización |
| `fixor-billing` | Las facturas, notas de crédito y débito, plazos de pago y envíos de las ventas de una empresa |
| `fixor-fixed-assets` | El registro de activos fijos de una empresa: activos, depreciación mensual, bajas, conciliación |
| `fixor-management-accounting` | El control de gestión de una empresa: movimientos, resultados por centro de costo y de beneficio, excepciones, reasignaciones, conciliación con el libro mayor, inductores y las asignaciones mensuales |
| `fixor-finance` | Cuentas por cobrar y por pagar: lo que se debe, antigüedad, facturas de proveedor, retenciones de pago, tesorería, lotes de pago y cobranza |
| `fixor-assistance` | Los hallazgos del asistente en la contabilidad de una empresa, por qué cambió una cifra, y las fuentes de políticas que cita |
| `fixor-credit` | El crédito de clientes: pedidos bloqueados, límites, disponible y solicitudes de excepción |
| `fixor-banking` | Conciliación bancaria: importación de extractos, líneas, coincidencias propuestas, solicitudes de movimiento y la conciliación a una fecha de corte |
| `fixor-setup-store` | Configurar una tienda nueva desde el chat |
| `fixor-import-catalog` | Cargar muchos registros desde un archivo, con una simulación primero |
| `fixor-cut-over` | Pasar los saldos y el trabajo abierto de una empresa a Fixor en una fecha: el plan, los lotes, el ensayo, la conciliación y el acta firmada |
| `fixor-migrate-erp` | Pasar los datos maestros desde NavaSoft, SAP Business One u Odoo |

## Contribuir

Este repositorio se publica desde el repositorio principal de Fixor y no acepta pull requests. Cada versión lo sobrescribe. Reporta un problema a tu contacto en Fixor.
