## Concepto clave
Patrones para que los agentes se recuperen de errores en vez de bloquearse: los errores como "currículo" (le enseñan al agente qué hacer distinto), no solo como fallos.

## Archivos relevantes
| Archivo | Qué hace |
|---|---|
| `expense_server.py` | Servidor MCP que demuestra todos los patrones de Failing Forward |
| `expense_agent.py` | Agente que aprende de los errores para completar tareas de gastos |
| `test_failing_forward.py` | Tests de todos los patrones |

## Patrones cubiertos
| Patrón | Qué hace |
|---|---|
| Response-as-Instruction | Las respuestas incluyen `next_action` y `hint` |
| Errors as Curriculum | Validación de `submit_expense` con guía incluida |
| Error Chains | `request_late_expense_approval` → `check_approval_status` |
| Pre-filled Parameters | `suggested_params` en las respuestas de error |
| Alternative Actions | Array `alternatives` en las respuestas |

## Cómo lo ejecuté

```bash
cd 02-failing-forward/python-code
pip install -r requirements.txt
python expense_server.py
python expense_agent.py "petición de ejemplo"
```

## Qué me costó entender
(anota aquí lo que te resultó confuso)

## Aplicación a mi proyecto
(cómo conecta esto con tu servidor MCP en el VPS de OVH)