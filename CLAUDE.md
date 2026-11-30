# Carlos Panadés – Contexto del repo

Planificación nutricional de un cliente de Guille (NutriLogos). **Repo público** (GitHub Pages). Este repo es la fuente de verdad del plan; se gestiona desde aquí, no desde el chat.

## Idioma
- Todo en **español** (plan, notas, commits). El plan se redacta en segunda persona ("tu rendimiento", "tu tolerancia").

## Archivos
```
index.html                                  plan del cliente (HTML autónomo, estilo app NutriLogos); se llama index.html para que Pages lo publique (en la documentación del cliente figura como carlos-panades.html)
Logo.png                                    icono (apple-touch-icon)
_headers.txt                                cabeceras de caché (no-cache)
INSTRUCCIONES_NUTRILOGOS_v6.1.txt           guía del plan HTML (estructura, estilo, datos, checklist y plantilla completa); copia de la del repo maestro
CLAUDE.md                                   este archivo
```
- `index.html` = plan ya en estilo app (no hay versión aparte ni sufijo `_app`).
- Los PDFs de antropometría y bioimpedancia ya no están en el repo y el HTML no los enlaza.

## Estructura de `index.html`
Orden: h1 + subtítulo → Objetivo → Impresiones del profesional → **Tu semana** (selector A/B) → Menú semanal de un vistazo (`#printArea`) → Menú desarrollado por días → Lista de compra semanal.
- Datos en JS: `daysA[]` y `daysB[]` (7 días; cada comida con `type`, `time`, `name`, `desc` separado por `\n`, `short`, `note`, `libre`; en B, lunes a jueves son los mismos objetos que en A) y `shopA[]` / `shopB[]` (lista de compra de cada semana). `weeks` los une y `setWeek()` reconstruye tabla, días y lista.
- **Selector de semana** (desviación de la guía v6.1, específica de este plan): dos pastillas bajo Impresiones. Recuerda la última elegida en `localStorage` (clave `carlos_semana`, con try/catch) y por defecto abre la A. El título de la tabla (`#printTitle`) indica la semana al imprimir. No tocar el `@media print`.
- Si cambia una comida de lunes a jueves, cambia en las dos semanas (son comunes).
- La tabla semanal se genera desde `short` de cada comida; si cambia una comida, actualizar `short`, `desc`, `note` **y** la lista de compra de la semana que corresponda.
- Sin suplementación, sin recetas, sin batch cooking en este plan (los hooks existen en el JS pero no se usan).

## Estilo
- Estructura, estilo app, JS y reglas: `INSTRUCCIONES_NUTRILOGOS_v6.1.txt` (sustituye a las antiguas v5.0 y v1.0, que ya no están en este repo; siguen en el historial de Git).
- La guía omite del HTML la descripción del cliente, el perfil con métricas y la próxima revisión (la app ya los muestra). Es la variante de este plan.
- Este `index.html` se creó con la v5.0 + v1.0; no hace falta rehacerlo con la plantilla nueva salvo que Guille lo pida. El selector de dos semanas es una adición propia de este plan.
- Tras cualquier cambio: comprobar JS con `node --check` (extrayendo el `<script>`), revisar en móvil (~430 px) y escritorio, y que el `@media print` siga intacto.
- Objetivo redactado como "base plant-based" (sin "100%").

## Criterios nutricionales del plan (decididos con Guille)
- Enfoque: base animal con transición progresiva a plant-based (preferencias, practicidad, tolerancia digestiva).
- 4 comidas: Almuerzo, Comida, Merienda (solo días de entreno/pre-partido) y Cena. No desayuna de forma tradicional.
- Dos semanas, que Carlos elige según dónde juegue (alta desde la revisión del 28/11/2026):
  - **Semana A (partido domingo):** entreno L/X/J (19h) y S (9:30h); partido D (tarde). Descanso M y V.
  - **Semana B (partido sábado):** entreno L/X/J (19h) y V suave (19h, 2-3/10; víspera); partido S (tarde, ~16:30 orientativo, por eso las comidas se indican en horas antes del partido); D descanso/recuperación sin restringir (carbohidrato moderado y proteína completa). Descanso M y D.
  - Lunes a jueves iguales en A y B. Legumbres solo en días sin entreno (A: martes y viernes; B: martes y domingo). Jamón y huevo 1 vez/semana (B: jamón el domingo). Arroz blanco en la víspera (A: sábado; B: viernes).
- Legumbres solo en días sin entreno, formato ensalada, cantidad gradual (tolerancia digestiva).
- Huevo y jamón serrano: 1 vez/semana cada uno. AOVE moderado. Pescado azul pequeño en cenas. Pechuga preferida, también pavo.
- Pan integral/centeno por defecto; pan blanco solo pre-entreno/pre-partido. Arroz blanco víspera de partido.
- Exclusión: dátil (sustituir por guayaba, ½ plátano o pasas).
- Cena libre post-partido: carbohidrato como base, sin llamarla "capricho".
- Sin batch cooking; cocina a diario (horno, air fryer, fogones, 15-45 min).

## Objetivo energético (decidido con Guille)
- Déficit calórico **moderado de 300-500 kcal** respecto al gasto, con periodización de carbohidratos (más en entreno/partido, menos en descanso) y sin perder rendimiento.
- Cálculo NutriLogos (20/10/2026): BMR 1846 kcal (rango 1606-2086) · TDEE 2861 · **objetivo 2432 kcal/día** (≈ −430 kcal; pérdida ≈ 0,47 %/semana) · P 133 g (22 %) · G 68 g (25 %) · HC 323 g (53 %) · masa libre de grasa 75 kg.
- **Cálculo NutriLogos del 30/11/2026 (vigente):** BMR 1840 kcal (rango 1600-2079) · TDEE 2851 · calculadora: 2566 kcal/día (≈ −285; pérdida ≈ 0,31 %/semana) · P 99 g (15 %, 1,2 g/kg) · G 71 g (25 %) · HC 382 g (60 %) · masa libre de grasa 75,8 kg.
- **Decisión de Guille (30/11/2026): déficit de 320-350 kcal** (objetivo ≈ 2500-2530 kcal/día), algo mayor que el de la calculadora, para asegurar el progreso. Con el déficit moderado y ya cerca del punto óptimo, la fase es consolidar: prioridad a periodizar carbohidratos y proteger el rendimiento, no a recortar más.
- **Proteína del menú: ~110 g (≈1,3 g/kg), se mantiene** (decisión de Guille: cumple ampliamente). Si hay que aumentar algo, son carbohidratos, no proteína. La calculadora la marca como baja (99 g = 1,2 g/kg); está decidido y el menú queda por encima.
- Los 133 g de proteína salen de la nueva valoración (el cliente ha bajado ~3 kg respecto a la inicial).
- **Proteína: techo de 1,6 g/kg de peso.** Con su historial es suficiente para cubrir requerimientos con margen; no subir más con la evidencia actual (decisión de Guille).
- Menú de la revisión del 28/11/2026 (estimación orientativa, tablas estándar, ±10-15 %; la cena libre se supone ~720 kcal y ~100 g de HC): **semana A ~1745 kcal/día, P ~110 g (1,33 g/kg), HC ~248 g (3,0 g/kg); semana B ~1750 kcal/día, P ~109 g, HC ~243 g**. Reparto de HC (g/kg): A = L 2,9 · M 2,0 · X 3,2 · J 2,7 · V 2,0 · S 4,3 · D 4,0; B = L 2,9 · M 2,0 · X 3,2 · J 2,7 · V 3,9 · S 4,0 · D 2,0. El aumento de carbohidrato en víspera y partido se compensó con menos grasa de día de descanso, así que el menú es prácticamente neutro en energía respecto al del 17/10 (~+10 kcal/día). El martes queda como el día más bajo (~1240 kcal escritas, descanso).
- Menú de la revisión del 17/10/2026 (estimación orientativa): ~1630 kcal/día escritas (~1700 con el skyr opcional), P ~103-115 g (≈1,2-1,4 g/kg). Con extras no escritos (alcohol, comidas fuera, cena libre real; ~150-300 kcal/día) y un gasto central estimado ~2300-2400, el déficit estimado es de ~350-400 kcal. Resultado observado 17/10 → 28/11 (6 semanas): −0,65 kg (≈ −0,11 kg/semana, equivale a ~120 kcal/día si todo fuera tejido), con Σ8 −8 mm: progreso de recomposición más que de peso. Por decisión de Guille **no se piden pesadas en ayunas** por ahora; el seguimiento es por pliegues.
- Alcohol y extras: los cuenta Guille, **no aparecen en el plan**.

## Resultados y objetivos de la revisión (28/11/2026)
- Resultados 28/11 (comparado con 17/10): peso 82,5 kg (−0,65) · Σ6 42,5 mm (47,8) · Σ8 50,8 mm (58,8) · % graso Durnin-Womersley 8,1 % (9,8; Σ4 20,3 mm) · cintura 84,2 cm (85,8) · bioimpedancia (09:30) 13,0 % de grasa (13,1), masa libre de grasa 71,7 kg (72,2), músculo esquelético 46,3 kg. La bajada de pliegues se concentra en el tronco (Σ subescapular+supraespinal+abdominal+cresta: 30,0 → 23,3 mm); extremidades casi iguales. Áreas musculares calculadas: muslo +3 %, pierna −1 %, brazo −7 % (a vigilar; el perímetro de cadera +2,6 cm se considera error de medida).
- **Objetivos para la próxima revisión (decididos con Guille):** pliegues como referencia principal: **Σ8 <50 mm** y **Σ6 entre 35 y 45 mm** (no bajar de 35). Bioimpedancia como referencia secundaria: % graso hacia 12,5 % (13,0 ahora) sin perder masa libre de grasa (≥71,7 kg). Muslo y pierna estables (seguimiento, sin objetivo propio). Durnin-Womersley ya está por debajo del objetivo previo (9-9,5 %): mantener. No son convertibles entre sí (pliegues vs bioimpedancia discrepan).
- Bioimpedancia siguiente: por la mañana, como las dos últimas.
- Referencia anterior (17/10/2026): Σ6 <45, Σ8 <56, bioimpedancia 12,5 %.

## Cantidades de referencia del menú
- Arroz integral (lunes): 125 g precocinado (~210 kcal) o 80 g en crudo. Arroz blanco de la víspera: 180 g en crudo en la semana A (sábado, tras el entreno de la mañana) y 150 g en la B (viernes). Quinoa (jueves): 125 g. Pasta integral (miércoles): 100 g en crudo. Pasta blanca pre-partido: 130 g en crudo. Sin "vasito" en el texto, solo gramos.
- Legumbres en días sin entreno: ≈180 g escurridas. Pescado de las cenas: 170 g. Patata en la cena: 300 g (L/X/J y viernes), 250 g (martes), 350 g (sábado de la semana A), 300 g (domingo B). Nueces: 20 g en el almuerzo de L/X/J; 10 g en los días de descanso (martes y viernes A, domingo B). Aguacate: ¼ de unidad (martes y jueves). AOVE: 1 cucharadita, solo en la comida de lunes y en la del viernes B; sin AOVE en el almuerzo de lunes y miércoles.
- Semana A, sábado: snack post-entreno fijo (~11:30: tostada de pan blanco con mermelada y fruta; el skyr es opcional) entre el pre-entreno de las 7:30 y la comida.
- Opcionales: skyr o griego ligero (125 g) a media mañana con algo de fruta; una onza de chocolate negro ≥85 % tras la cena.
- Cafeína antes de entrenar: ≤200 mg, al menos 60 min antes.

## Forma de trabajo
- Revisión con el cliente aprox. **mensual**: bioimpedancia, antropometría y consulta (fuera de este repo). Con esos datos se valora el mes y se discuten aquí los cambios del plan.
- No cambiar cantidades del menú entre revisiones salvo petición de Guille.
- El plan se actualizó en la revisión del 28/11/2026 (dos semanas, periodización de carbohidratos, textos y objetivos).

## Decisiones cerradas
- Revisiones: se gestionan fuera de este repo; no tocar la sección ni preocuparse de fechas.
- Estilo: el de la app (guía v6.1).
- Repo y HTML se quedan **públicos y con los datos actuales** hasta la próxima revisión; entonces se actualizan.
- Desde la revisión del 28/11/2026 hay dos semanas (A: partido domingo, B: partido sábado) con selector que recuerda la última elegida; Carlos la cambia cuando lo necesita.
- El colesterol (analítica anterior) se mantiene en el HTML público por decisión de Guille (30/11/2026); el HTML añade que esperamos ver mejoras en futuras analíticas por la fibra y los vegetales integrales.
- El lenguaje actual del plan (impresiones, subtítulo) se mantiene.
- Hallazgos fuera del ámbito nutricional: no se comunican al cliente y no se escriben en el repo.

## Privacidad (repo público)
- Todo lo que está aquí es público. Los datos clínicos detallados (analíticas, hallazgos fuera de ámbito nutricional, notas internas) **no van en el repo**: viven en el .md del cliente fuera del repo. No subir ese .md ni PDFs de pruebas.
- Antes de subir cualquier archivo nuevo, pensar si se publicará por Pages.
- `index.html` muestra datos de salud con nombre del cliente en una URL pública: Guille lo mantiene así hasta la próxima revisión.

## Reglas de trabajo
- No renombrar archivos (PDFs, etc.) del cliente de forma unilateral al depurar; si falla un enlace, pedir primero la URL en vivo de GitHub Pages.
- Ramas: desarrollar en la rama asignada a la sesión; no tocar `main` directamente.
- PR y merge: se puede abrir PR siempre que haga falta; **fusionar solo cuando Guille lo diga** en el chat.
