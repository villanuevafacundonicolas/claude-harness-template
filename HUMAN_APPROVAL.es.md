# Aprobación humana y auditoría

Las reglas para el momento en que el trabajo de un agente toca una decisión real: cuándo frena, quién escribe los datos, cómo aprueba una persona y cómo cada corrección mejora la próxima vez. Versión en inglés: [`HUMAN_APPROVAL.md`](HUMAN_APPROVAL.md).

## Cuándo el agente frena y pregunta

| Situación | Qué hace el agente | Por qué |
|---|---|---|
| No está seguro (debajo del umbral de certeza) | Frena y hace una sola pregunta corta | Un supuesto equivocado cuesta más que una pregunta |
| Dos reglas se contradicen | Frena, muestra las dos reglas juntas y no hace nada | Elegir una en silencio es una decisión que nadie aprobó |
| Ninguna regla cubre el caso | No decide. Lo marca como hueco, con el caso adjunto | Un hueco visible se vuelve regla; un hueco tapado con un supuesto se vuelve costumbre |
| La acción no se puede deshacer | Espera un "dale" explícito, siempre | Ver los puntos de control fijos en `BOUNDARIES.md` |
| El mismo caso falló dos veces | Deja de reintentar y avisa | Reintentar esconde problemas; avisar los muestra |

## Quién escribe los datos

| Regla | En la práctica |
|---|---|
| La persona elige, el sistema escribe | La persona elige una opción (aprobar, rechazar, una de una lista). El sistema la escribe con el formato correcto |
| Nadie carga datos a mano | Lo tipeado a mano rompe convenciones de nombres y los reportes que vienen después |
| El agente nunca escribe fuera de sus campos | Cada agente tiene por escrito qué puede cambiar |

## La bandeja de aprobación

Toda acción que necesita a una persona llega a una sola bandeja, como propuesta. La misma forma para un mail, una excepción o un pago.

| Campo | Ejemplo |
|---|---|
| A quién afecta | Candidata: Lucía Paredes (ficticia) |
| De qué proceso | Búsqueda de Analista de Datos |
| Qué tipo de caso | Rindió la evaluación sin estar en la lista |
| Acción propuesta | Sumarla a la búsqueda, etapa Evaluación |
| Opciones | Aprobar · Rechazar · Elegir otra etapa |
| Evidencia | Link al registro en el que se basa la propuesta |

Una propuesta sin estos campos no le llega a una persona. Vuelve al agente.

## El registro de auditoría

| Se registra siempre | Por qué |
|---|---|
| Quién actuó (persona o agente, con nombre) | No hay cambios anónimos |
| Qué cambió, antes y después | Para poder deshacerlo |
| Por qué: la regla o la aprobación detrás | Para poder explicarlo después |
| Cuándo | El orden importa si hay un reclamo |

El registro solo suma líneas. Los agentes pueden escribir en él, nunca editarlo ni borrarlo.

## Las correcciones se vuelven reglas y pruebas

| Paso | Qué pasa |
|---|---|
| 1. Una persona corrige al agente | La bandeja guarda la corrección, no solo la respuesta final |
| 2. La corrección se vuelve regla | Se escribe en la bitácora de decisiones, con fecha y motivo |
| 3. El caso se vuelve prueba | Entra al set de evaluación, con la respuesta correcta escrita antes de correrlo |
| 4. Cada cambio corre las pruebas | Un cambio que rompe un caso viejo no sale |

## Reglas propias de selección

| Regla | Por qué |
|---|---|
| Un rechazo nunca sale sin la firma de una persona | Rechazar a alguien es una decisión sobre una persona, no una tarea |
| Los datos del candidato se muestran según quién mira | El cliente ve el resumen de la shortlist; el revisor ve el CV; solo quien recluta ve notas y pretensiones |
| Un puntaje o un test nunca descarta solo | Ordena la entrevista, no la reemplaza |
| Sin filtros por edad, género ni ningún rasgo protegido | Ni en búsquedas, ni en gráficas, ni en reglas |
| Los ejemplos y los sets de prueba usan personas ficticias | Ningún candidato real aparece en una demo ni en un eval |

## Política o control real

Como el resto del repo, casi todas estas reglas son política: dependen de que el agente las siga. La bandeja y el registro que solo suma líneas son las dos que tiene que garantizar el sistema mismo, porque son lo que una persona revisa después.
