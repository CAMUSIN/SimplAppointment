# 18 · Hipótesis H-01 — segmento estética y bienestar

**Fecha: 2026-08-06. Estado: HIPÓTESIS REGISTRADA — no es alcance, no es vertical abierta.**

Este documento registra un hallazgo de mercado no buscado y lo convierte en una hipótesis con criterios objetivos de apertura. **No modifica el alcance del MVP ni la Ruta A condicionada de docs/13.** Existe para que el hallazgo no se pierda y para que la decisión de perseguirlo se tome con umbrales, no con entusiasmo.

## 1. El hallazgo

Una cosmetóloga (contacto directo del fundador, conversación informal, **n=1**) manifestó que le sería útil una agenda con:

1. Historial de tratamientos aplicados a cada cliente (no expediente clínico).
2. Consentimientos informados — los ocupa en su práctica.

Es decir: **dos de las tres piezas del núcleo que docs/15 ya validó con clínicas dentales** (agenda + recordatorios + consentimientos), en un segmento que no formaba parte de la investigación.

## 2. Por qué merece registrarse

| # | Razón | Evidencia |
|---|---|---|
| 1 | Refuerza la tesis transversal del proyecto: el núcleo se vende fuera de odontología sin reescritura | docs/16 — "una vertical futura es otro paquete sobre los mismos transversales" |
| 2 | Valida por adelantado la decisión de diseño de P3: el consentimiento informado NO es una feature dental sino un motor genérico. La estética sería su segunda familia de plantillas | docs/16 §P3 — "la NOM-013 solo es su primera plantilla" |
| 3 | Es **cobertura del riesgo de Ruta C**, no distracción: el pivote C2 de docs/13 es exactamente un micro-producto de consentimientos. Este segmento le añadiría un comprador identificado | docs/13 §Ruta C, C2 |
| 4 | El gancho comercial de docs/15 (agenda + recordatorios como entrada) aplica igual, y el ciclo de venta a un profesional individual es más corto que a una clínica con socios | docs/15 hallazgo 1 (orden de venta) |

## 3. Qué sería el producto, si se abriera

Composición **P2 (agenda) + P3 (consentimientos) + P6 (identidad)** más un historial de procedimientos ligero. **Sin P1** — sin expediente clínico, sin FHIR, sin NOM-004. Sin login del paciente.

La diferencia con el paquete dental no es de módulos activados solamente: es que **desaparece el producto que hace pesado al sistema**. Ese es todo el atractivo de la hipótesis y también su principal riesgo (ver §6).

## 4. Lo que este documento NO decide

Se registra explícitamente como pendiente, para que nadie lo asuma resuelto:

- **Si se abre o no la vertical.** Depende de los umbrales de §5.
- **Si comparte código con el núcleo o es codebase aparte.** Existe un tercer camino ya previsto en el proyecto: AE-05 permite arrancar la misma imagen con un subconjunto de módulos (`MODULES=agenda,consentimientos`), lo que daría dos productos comerciales sobre un solo código. Se decide en el ADD, no aquí.
- **Stack e infraestructura.** La discusión Vercel/Supabase vs. Vercel/AWS-México no procede hasta saber si §7 concluye que hay o no datos de salud de por medio. Si no los hay, la restricción de residencia (que es decisión de producto, no obligación legal — docs/16) no aplica a este segmento.
- **Precio, nombre e identificador de producto.**

## 5. Qué tendría que ser cierto para abrir la vertical

Umbrales objetivos, en el espíritu de docs/13. **Deben cumplirse los tres:**

| # | Umbral | Cómo se mide |
|---|---|---|
| U-1 | El MVP dental tiene su **FDD congelado y su ADD decidido** | Actualizado 2026-08-06: los compromisos de piloto dejaron de ser condición de avance (docs/13), así que el umbral pasa de "demanda comprometida" a "vertical dental con el diseño cerrado". La intención es la misma: sin esto, abrir un segundo segmento es dispersión, no diversificación |
| U-2 | ≥4 profesionales de estética responden el mismo instrumento de docs/12b y ≥3 declaran disposición a pagar | Mismo instrumento = resultados comparables con docs/15. Con otro instrumento, no se aprende nada |
| U-3 | El dictamen legal (§7) confirma que el historial de procedimientos estéticos NO constituye dato de salud sensible en la práctica objetivo | Si sí lo constituye, el segmento hereda todo el peso regulatorio del núcleo y pierde su ventaja |

Si U-1 falla, la hipótesis se congela sin evaluar las demás. Si U-2 falla, se archiva. Si U-3 falla, el segmento sigue siendo viable pero deja de ser "ligero" y se replantea como vertical normal sobre el núcleo completo.

## 6. Riesgos

| # | Riesgo | Mitigación |
|---|---|---|
| R-1 | **Dilución de foco.** El riesgo #1 del proyecto (docs/09) es la indisciplina de alcance, y aplica igual a segmentos que a features. AGENTS.md regla 10: lo que no está en el FDD está fuera | U-1: no se abre nada antes de cerrar Fase 0 |
| R-2 | **Promediar segmentos.** docs/13 §B2 advierte explícitamente contra diseñar para el promedio de segmentos heterogéneos. Diseñar dental y estética "casi al parejo" es la forma más directa de caer en esto | Si se abre, se diseña una vertical a la vez, como manda la regla de docs/16 (transversal en diseño, una vertical a la vez en go-to-market) |
| R-3 | **Dos stacks, un fundador.** Dos infraestructuras implican dos esquemas de respaldo, recuperación, auditoría y respuesta a incidentes. El programa de `auditorias/` se duplicaría | Evaluar primero el camino AE-05 (un código, dos empaques) antes que dos despliegues |
| R-4 | **Cliente que crece.** Un cliente de estética que incorpora un médico o procedimientos invasivos necesita migrar al núcleo completo. Sin ruta de migración diseñada, es un cliente que no se puede promover | Si se abre la vertical, la portabilidad hacia P1 es requisito del FDD, no un extra |
| R-5 | **Evidencia n=1.** Una conversación informal no es señal de mercado | U-2 |

## 7. Preguntas abiertas para el despacho — [VALIDAR]

Se agregan al brief legal de docs/10 (actividad 0.2 de docs/13). **Ninguna está resuelta.**

1. ¿Un historial de procedimientos estéticos —fecha, procedimiento, producto y lote aplicado, fotografías de antes y después, observaciones— constituye **dato personal sensible de salud** bajo la LFPDPPP? La respuesta cambia por completo el perfil de cumplimiento del segmento.
2. ¿Dónde está la frontera entre cosmetología y acto médico en México? La práctica puramente estética no lo es; los procedimientos invasivos (aplicaciones inyectables, láser, peelings profundos) sí caen bajo supervisión sanitaria. **El software no puede saber de qué lado está su usuario** — hay que decidir si se restringe contractualmente o se cubre técnicamente.
3. ¿Qué naturaleza jurídica tiene el consentimiento informado en estética? No es NOM-013 ni NOM-004; presumiblemente es responsabilidad civil más consentimiento de datos. ¿Le aplican igual los requisitos probatorios RT-01/RT-02?
4. ¿Aplica alguna NOM o disposición COFEPRIS específica a establecimientos de belleza que realicen procedimientos invasivos?

## 8. Impacto en el diseño actual

**Cercano a cero, y esa es la conclusión importante.** No hay que rediseñar nada hoy porque las decisiones que harían viable este segmento ya están tomadas por otras razones:

- P3 ya es un motor genérico de plantillas por procedimiento y norma, no un módulo dental (docs/16).
- P2 ya se relaciona con P1 sólo por referencia al paciente (docs/16), así que es separable.
- AE-04 y AE-05 ya proveen el mecanismo de empaquetado por módulos.

La única acción de diseño derivada: **al redactar los FDD de P2 y P3 (actividad 0.3 de docs/13), verificar que no se cuelen supuestos dentales en los productos transversales.** Eso es una revisión de consistencia que ya correspondía hacer, no trabajo nuevo.

## 9. Estado y revisión

Revisar cuando se cierre Fase 0 de docs/13. Si para entonces U-1 no se cumplió, este documento se archiva sin evaluar U-2 y U-3.
