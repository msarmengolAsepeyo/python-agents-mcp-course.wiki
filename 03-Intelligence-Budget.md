## Concepto clave
Cuánta "inteligencia" (razonamiento del LLM) delegar al agente vs. precargarla en las tools. Comparación agent-heavy vs. tool-heavy vs. híbrido.

## Archivos relevantes
| Archivo | Qué hace |
|---|---|
| `agent_heavy_server.py` | Enfoque de tools mínimas — el agente procesa casi todo |
| `tool_heavy_server.py` | Enfoque de tools ricas — preprocesan datos para el agente |
| `hybrid_server.py` | Enfoque equilibrado entre ambos |
| `scripted_orchestration_server.py` | Tools que permiten al agente escribir scripts para operaciones por lotes |
| `self_prompting_server.py` | Tools que hacen llamadas aisladas al LLM para razonamiento semántico |
| `validate_at_source_server.py` | Tools con validación en capas (formato → negocio → semántica) |

## Patrones cubiertos
| Patrón | Qué hace |
|---|---|
| Intelligence Budget | Comparativa agent-heavy vs. tool-heavy |
| Scripted Orchestration | Tool `execute_script` para operaciones por lotes |
| Self-Prompting | Llamadas aisladas al LLM dentro de las tools |
| Validate at Source | Pila de validación en capas |

## Cómo lo ejecuté

```bash
cd 03-intelligence-budget/python-code
pip install -r requirements.txt
python agent_heavy_server.py
python tool_heavy_server.py
python hybrid_server.py
python test_all.py
```

## Qué me costó entender
(anota aquí lo que te resultó confuso)

## Aplicación a mi proyecto
(cómo conecta esto con tu servidor MCP en el VPS de OVH)