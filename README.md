# Automatización de la búsqueda de licitaciones públicas

Caso de estudio de un proceso que rediseñé y automaticé en una consultora de ingeniería.
No incluye código, datos ni criterios comerciales del empleador.

## Resumen

Cada equipo comercial revisaba a mano el listado diario de licitaciones de
[Mercado Público](https://www.mercadopublico.cl), unas 12.000 publicaciones, para encontrar
las que le servían. Esa revisión tomaba entre 2 y 5 horas al día por equipo.

Diseñé y construí en Python un pipeline que descarga el listado, lo filtra con reglas que
el propio equipo edita en Excel y entrega un reporte con unas 300 licitaciones relevantes.
La ejecución completa toma alrededor de 4 minutos y se validó con datos reales del portal.

## Problema

Mercado Público publica cada día alrededor de 12.000 licitaciones. Cada equipo comercial
las revisaba a mano para quedarse con las de su especialidad. La revisión dependía del
criterio y del cansancio de quien la hacía, y una licitación relevante podía pasar
inadvertida.

## Proceso manual (AS-IS)

![Proceso manual en BPMN 2.0](diagramas/as-is.png)

1. Abrir el listado diario del portal.
2. Leer nombre, organismo y categoría de cada licitación.
3. Decidir a mano si le sirve al equipo.
4. Consultar la ficha completa de las elegidas.
5. Registrarlas en una planilla de seguimiento.

## Proceso rediseñado (TO-BE)

![Proceso automatizado en BPMN 2.0](diagramas/to-be.png)

1. **Verificación del entorno.** Un panel de estado revisa que todo esté listo antes de
   ejecutar.
2. **Descarga** del listado diario desde la API oficial.
3. **Auditoría** de categorías nuevas que las reglas todavía no contemplan.
4. **Filtrado en tres fases.** Primero entra lo que contiene palabras de inclusión; luego
   sale lo que contiene palabras de exclusión; al final, una lista de rescate recupera
   excepciones que la exclusión habría descartado.
5. **Enriquecimiento** de cada licitación filtrada con la API oficial.
6. **Reporte** en Excel, con montos convertidos a CLP, UTM y USD. Si la API de la CMF no
   entrega el valor UTM, se usa uno de respaldo.
7. **Incremental:** aparte, solo lo nuevo respecto del histórico.

Las reglas viven en una planilla que el equipo edita sin tocar código, y el sistema se
opera desde una interfaz con botones y un panel de estado.

## Resultado

| | Antes | Después |
| --- | --- | --- |
| Tiempo de revisión | 2 a 5 horas diarias por equipo | Unos 4 minutos por ejecución |
| Licitaciones a revisar | ~12.000 | ~300 |
| Criterio de selección | El de cada persona, cada día | Reglas escritas y editables por el equipo |

La columna "Después" describe lo que hace el sistema. No hay registro de cuántos equipos
lo adoptaron después de mi salida, así que este caso no afirma un ahorro total.

## Mi rol

Levanté cómo trabajaba cada equipo, definí con ellos las reglas de filtrado, diseñé el
flujo y lo implementé en Python (pandas, openpyxl y la API de Mercado Público), con
pruebas automatizadas.

## Diagramas

Los archivos `.bpmn` de la carpeta [`diagramas/`](diagramas/) se abren y editan en
[demo.bpmn.io](https://demo.bpmn.io) o en Camunda Modeler.
