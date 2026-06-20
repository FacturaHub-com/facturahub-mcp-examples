# facturahub-mcp-examples

> Conecta **FacturaHub** a tu asistente de IA (Claude, Cursor, ChatGPT) por **MCP** y gestiona tu facturación hablando. Ejemplos de configuración y prompts.

**Parte del ecosistema [FacturaHub](https://facturahub.com?utm_source=github&utm_medium=referral&utm_campaign=mcp-examples)** — facturación en España, **Verifactu**, **IVA**, **Modelo 303** y automatización fiscal con IA.

El servidor MCP es [`facturahub-mcp`](https://github.com/FacturaHub-com/facturahub-mcp) (`npx -y facturahub-mcp`). Necesitas tu **API key** (Ajustes → Integraciones en facturahub.com).

---

## ¿Qué puedes hacer hablando?
- "Hazle una factura de 1.000 € + IVA a Acme S.L." → crea la factura.
- "¿Quién me debe?" → facturas vencidas.
- "Apunta este ticket de 48 € de gasolina" → gasto con su IVA.
- "¿Cuánto IVA pago este trimestre?" → resumen para el Modelo 303.
- "Dame el P&L de este mes" → pérdidas y ganancias.

## Claude Desktop
`claude_desktop_config.json` → ver [configs/claude_desktop_config.json](configs/claude_desktop_config.json):

```json
{
  "mcpServers": {
    "facturahub": {
      "command": "npx",
      "args": ["-y", "facturahub-mcp"],
      "env": { "FACTURAHUB_API_KEY": "tu-api-key" }
    }
  }
}
```

## Cursor
En `~/.cursor/mcp.json` (o el `mcp.json` del proyecto), mismo bloque `mcpServers` que arriba.

## Claude Code
```bash
claude mcp add facturahub --command "npx" --args "-y" "facturahub-mcp" \
  --env "FACTURAHUB_API_KEY=tu-api-key"
```

## ChatGPT
Dos formas, según tu plan de ChatGPT (ver [chatgpt.md](chatgpt.md)):
1. **Conector MCP** — en ChatGPT con soporte de conectores/MCP, añade el servidor `facturahub-mcp` como conector y autoriza con tu API key.
2. **GPT personalizado con Actions** — crea un GPT y pega nuestra **OpenAPI** (`https://facturahub.com/openapi.json`) como Action, con autenticación por cabecera `x-api-key`. El GPT podrá crear facturas, registrar gastos y consultar informes directamente.

## Prompts de ejemplo
Ver [prompts.md](prompts.md) — una batería de frases listas para copiar.

---

## Ecosistema FacturaHub
- 🌐 [FacturaHub](https://facturahub.com?utm_source=github&utm_medium=referral&utm_campaign=mcp-examples) — la app (gratis, Verifactu incluido)
- 🤖 [facturahub-mcp](https://github.com/FacturaHub-com/facturahub-mcp) — servidor MCP
- 🔌 [facturahub-api](https://github.com/FacturaHub-com/facturahub-api) — API REST + OpenAPI 3.1
- 🧾 [facturahub-verifactu](https://github.com/FacturaHub-com/facturahub-verifactu) — Verifactu por API
- ⚙️ [facturahub-n8n](https://github.com/FacturaHub-com/facturahub-n8n) · [n8n-nodes-facturahub](https://github.com/FacturaHub-com/n8n-nodes-facturahub)

Temas: Verifactu · Facturación electrónica · IVA · Modelo 303 · AEAT · MCP · Claude · ChatGPT · Autónomos · España
