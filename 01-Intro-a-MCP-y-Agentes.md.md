# Módulo 1: Intro a MCP y Agentes

## Concepto clave
El bucle del agente: PERCEIVE → DECIDE → ACT → OBSERVE.
MCP separa el "servidor de herramientas" del "agente que decide usarlas".

## Archivos relevantes
| Archivo | Qué hace |
|---|---|
| `server.py` | Servidor MCP básico con tools `list_files` y `read_file` |
| `agent.py` | Implementación del bucle del agente |
| `llm.py` | Integración con OpenAI/Anthropic/Gemini |

## Cómo lo ejecuté

\`\`\`bash
cd 01-intro-to-mcp-agents/python-code
pip install -r requirements.txt
python server.py
python agent.py "pregunta de ejemplo"
\`\`\`

## Qué me costó entender
(anota aquí lo que te resultó confuso)

## Aplicación a mi proyecto
(cómo conecta esto con tu servidor MCP en el VPS de OVH)