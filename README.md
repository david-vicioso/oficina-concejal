# Oficina de concejalía

Una oficina virtual con agentes de inteligencia artificial para el trabajo diario de concejalas y concejales. Funciona dentro de [claude.ai](https://claude.ai).

Cada sala de la oficina tiene un agente especializado:

| Sala | Qué hace |
|---|---|
| **Despacho** (jefatura de gabinete) | Prioriza tus tareas abiertas y redacta correos y escritos. |
| **Pleno y comisiones** | Resume órdenes del día y expedientes; prepara intervenciones, mociones, preguntas y ruegos. |
| **Comunicación** | Publicaciones para redes, notas de prensa y traducciones. |
| **Tus áreas** | Las que elijas: resúmenes, análisis de datos, explicación de normas, propuestas y escritos. |
| **Programa electoral** | Redacta apartados, propone medidas y revisa su viabilidad. |
| **Biblioteca** | Guardas tu ideario, tu estilo y tus documentos de referencia; todo el equipo de IA los tiene en cuenta. |

Además:

- **Trabajo en equipo:** los agentes se consultan entre sí cuando una parte del trabajo es de otra especialidad, y la jefatura de gabinete puede coordinar un encargo grande, repartirlo entre el equipo y devolverte el paquete completo.
- Cada tarea guarda su conversación: puedes dejarla y retomarla cuando quieras.
- Puedes adjuntar documentos (PDF, Word, texto) y capturas de pantalla.
- Redacta con lenguaje inclusivo y no sexista.
- Responde en castellano, catalán, valenciano, gallego o euskera.
- Se adapta a si estás en el gobierno municipal o en la oposición, y a la normativa de tu comunidad autónoma.
- Tus datos se guardan en tu propia cuenta de Claude. Nadie más los ve.
- Si conectas el conector **Parallel Search** en claude.ai, los agentes pueden buscar en internet y leer enlaces (BOE, boletines, webs municipales) y citan sus fuentes.
- Se puede usar en el móvil y en el ordenador, y se puede instalar como aplicación de escritorio desde la app de Claude.

## Cómo instalarla

Necesitas una cuenta en [claude.ai](https://claude.ai). Puede que algunas funciones requieran un plan de pago.

1. Descarga el archivo [`oficina-concejal.html`](oficina-concejal.html): ábrelo y pulsa el botón de descarga (*Download raw file*).
2. Entra en claude.ai y abre una conversación nueva.
3. Adjunta el archivo y escribe exactamente:

   > Publica este archivo como artefacto y declara las capacidades db, user, sample (con imágenes), desktop y mcp con el conector Parallel Search (herramientas web_search y web_fetch)

4. Abre la página que te crea Claude y rellena la **Configuración**: municipio, comunidad autónoma, gobierno u oposición, partido y áreas.
5. **Opcional, para que los agentes puedan leer internet:** en claude.ai, entra en Configuración → Conectores, busca **Parallel Search** y conéctalo. La primera vez que un agente lo use, Claude te pedirá permiso.
6. Para tenerla a mano: en el móvil, abre el enlace en el navegador y elige «Añadir a pantalla de inicio»; en el ordenador, guárdala en favoritos o instálala como app desde la app de escritorio de Claude.

> **Importante:** si al publicarla no se declaran las capacidades, el panel se abrirá pero sin inteligencia artificial y sin guardar en la nube. Si te pasa, pide a Claude que declare las capacidades del paso 3.

Abrir el archivo directamente desde GitHub o desde tu ordenador **no funciona**: la inteligencia artificial, el guardado y la búsqueda web solo están disponibles dentro de claude.ai.

## Para actualizar a una versión nueva

Descarga el archivo nuevo, abre una conversación en claude.ai, adjúntalo y pide:

> Actualiza mi artefacto «Oficina de concejalía» con este archivo

Tus tareas, tu configuración y tu Biblioteca se conservan, porque están guardadas en tu cuenta y no en el archivo.

## Avisos importantes

- **Protección de datos.** No introduzcas datos personales del vecindario ni del personal municipal (nombres, DNI, direcciones, expedientes personales). Usa textos anonimizados.
- **Revisión humana.** Todo lo que escriben los agentes son borradores. Revísalo siempre antes de usarlo en el Pleno, en un escrito oficial o en público.
- **Uso institucional.** Si la usas para trabajo municipal, conviene que tu ayuntamiento conozca y acepte el uso de herramientas de IA.
- Esta herramienta no es un producto oficial de ningún partido ni de Anthropic.

## Propuestas y errores

Si encuentras un error o tienes una idea para mejorarla, abre una [*issue*](../../issues) explicando qué ha pasado o qué propones.

## Licencia

[EUPL 1.2](LICENSE) (Licencia Pública de la Unión Europea). Se puede usar, adaptar y compartir; quien distribuya una versión modificada, debe mantener esta misma licencia.
