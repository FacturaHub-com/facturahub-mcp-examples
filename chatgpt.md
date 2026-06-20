# Conectar FacturaHub a ChatGPT

Hay dos caminos según tu plan de ChatGPT. En ambos necesitas tu **API key** de FacturaHub (Ajustes → Integraciones).

## Opción A — Conector MCP
Si tu ChatGPT soporta conectores/MCP (modo desarrollador o planes de pago):
1. Abre la configuración de conectores de ChatGPT.
2. Añade el servidor MCP de FacturaHub (`facturahub-mcp`, ejecutable con `npx -y facturahub-mcp`).
3. Configura la variable `FACTURAHUB_API_KEY` con tu API key.
4. Ya puedes pedirle a ChatGPT que cree facturas, registre gastos o consulte tu IVA.

## Opción B — GPT personalizado con Actions (OpenAPI)
Funciona en cualquier ChatGPT que permita crear GPTs:
1. Crea un GPT nuevo → **Configure** → **Actions** → **Create new action**.
2. En **Schema**, importa nuestra OpenAPI: `https://facturahub.com/openapi.json`.
3. En **Authentication**, elige *API Key* → tipo *Custom header* → nombre de cabecera `x-api-key` → pega tu API key.
4. Guarda. El GPT ya puede llamar a la API: crear facturas, gastos, clientes, emitir Verifactu y consultar informes.

### Instrucciones sugeridas para el GPT
```
Eres el asistente de facturación de un autónomo en España. Usas la API de FacturaHub
para crear facturas (con IVA e IRPF correctos), registrar gastos y consultar informes.
Antes de emitir una factura, muestra un resumen y pide confirmación: el usuario siempre
tiene la última palabra.
```

> Nota: el soporte de conectores/MCP en ChatGPT depende del plan y de la región. La opción B (Actions con OpenAPI) es la más portable.
