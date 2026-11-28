---
name: articulos-con-ia
description: Fabrica un artículo con IA en diez fases sin que suene a IA. Las seis primeras reúnen lo que el modelo no tiene (preguntas reales de Google, qué dicen los que ya salen primeros, tu experiencia con dato y fecha, perfil, tono); en la séptima redacta; las dos últimas lo corrigen contra criterios que se responden sí o no. Úsala cuando alguien quiera escribir un artículo o un post con IA, montar un briefing de contenido, sacar las preguntas reales de una búsqueda, o cuando un borrador le haya salido correcto y vacío.
---

# articulos-con-ia

El método con el que se fabrica un artículo que alguien lee y que una IA puede citar. Diez fases: **la IA solo escribe en la séptima**. Las seis primeras sirven para reunir lo que el modelo no tiene, y las dos últimas para comprobar que ha cumplido lo que se le pidió, que no es lo mismo que suene bien.

La idea que lo sostiene, en una frase: **la IA no escribe nada que merezca la pena hasta que le has dado algo que no tenía**.

## Qué necesitas

- **Markdown puro.** No hay script ni dependencias.
- **Un navegador**, el de la persona, para las fases 1 y 2: las preguntas se sacan de Google a mano y los competidores se leen de verdad. Si no hay forma de mirar Google, dilo y para en la fase 1 en vez de inventar preguntas verosímiles.
- **Un tema que la persona haya hecho**, no leído. Si no tiene ninguno, en `references/metodologia.md` hay un tema de repuesto para practicar.

## Material

| Fichero | Cuándo se usa |
|---|---|
| [`references/metodologia.md`](references/metodologia.md) | El método completo, fase por fase, con el prompt de cada una, los tiempos reales y la lista de comprobación |
| [`references/briefing-para-ia.md`](references/briefing-para-ia.md) | Fase 6. Doce secciones; la 8 es el esquema de encabezados y la 12, los criterios de aceptación |
| [`references/briefing-para-humano.md`](references/briefing-para-humano.md) | Fase 6. Una página en prosa, la que firma quien aprueba |
| [`references/caso-resuelto-ga4.md`](references/caso-resuelto-ga4.md) | Un caso real resuelto de punta a punta, con el artículo en sus dos versiones y las dos tablas de revisión |

## Cómo se usa

**Antes de la fase 0, una decisión de arquitectura** que mucha gente se salta: pregunta si lo que se va a escribir es un artículo de blog o una página que vende, y a qué página propia tiene que empujar el artículo. Mezclar las dos cosas da un blog que no posiciona y una landing que no convence.

Luego se recorren las fases en orden. Lee `references/metodologia.md` y sigue el prompt de cada fase tal como está escrito; no lo resumas ni lo mejores.

| | Fase | Quién la hace de verdad |
|:-:|---|---|
| 0 | El tema | la persona, y no se delega |
| 1 | Las preguntas que hace la gente | la persona, a mano, en Google |
| 2 | Qué dicen los que ya salen primeros | ella lee, tú contrastas |
| 3 | Su experiencia | **solo ella** |
| 4 | A quién le habla | ella da el dato, tú lo ordenas |
| 5 | El tono | ella decide, tú lo escribes |
| 6 | El briefing | los dos, y es la fase que más rinde |
| 7 | El borrador | tú, por fin |
| 8 | La revisión | tú compruebas, ella juzga |
| 9 | El bucle | tú corriges, ella decide cuándo parar |

## Las reglas que no se negocian

Son las que separan este método de pedirle un artículo a un chat. Si se salta una, el resultado es el borrador correcto y vacío de siempre.

1. **Las preguntas no se inventan.** Salen del recuadro «Otras preguntas», de las búsquedas relacionadas y del autocompletar, mirados a mano. Las que deduce un modelo son verosímiles, que no es lo mismo que reales. Dos semillas que valen el doble: añadir **«o»** saca las comparaciones y añadir **«no»**, las averías.
2. **No inventes ni un dato, ni una cifra, ni una fecha.** Si hace falta uno y no está en el material, escribe `[FALTA DATO: qué dato y quién lo tiene]` y sigue. Un modelo que admite lagunas se puede usar en producción; uno que suena seguro siempre, no.
3. **El esquema de encabezados se deduce, no se improvisa.** Cada H2 sale de una pregunta de la fase 1 y uno de ellos es el hueco de la fase 2. Y una prohibición que hay que escribir tal cual en el briefing: **no se añade, no se quita y no se renombra ningún encabezado**. Sin eso, el modelo mete una introducción, un «Qué es X» y una conclusión, porque es lo que ha visto un millón de veces.
4. **Un criterio de aceptación que no se responda con sí o con no no es un criterio.** «Que sea interesante» no se puede comprobar; «no aparece ninguna de las seis palabras prohibidas», sí. Con deseos en lugar de criterios, el bucle de la fase 9 no termina nunca.
5. **Revisar y corregir van en dos peticiones distintas.** Si haces las dos a la vez, devuelves un texto nuevo y ya nadie sabe qué ha cambiado ni por qué.
6. **Los caracteres los cuenta la persona.** Los modelos cuentan mal y lo afirman con seguridad.
7. **El último sello es humano.** Al final del bucle suele quedar un criterio sin cumplir, y casi siempre es el que necesita que alguien vaya a buscar un dato fuera. Eso no lo cierra la IA: lo cierra una persona escribiendo un correo. Dilo en vez de taparlo.

## Dónde se tuerce esto

- **Decidir el hueco antes de leer a los competidores.** La tesis con la que se llega («nadie explica esto») suele ser falsa. Cuando lo es, se estrecha el hueco hasta que vuelva a ser verdad; un hueco estrecho es defendible y uno ancho, no.
- **Pedir el briefing y el borrador en el mismo mensaje.** El briefing es la fase que más rinde justo porque se trabaja aparte.
- **Dejar `[SUPUESTO]` sin resolver** en el perfil de la fase 4. Un perfil lleno de suposiciones sin marcar es igual de inútil que no tener perfil, con el agravante de que parece que lo tienes.
- **Que todo acabe en «conviene formarse»** o en el producto de quien escribe. Si el artículo no dice también qué parte se arregla sin pagar a nadie, se lee como un folleto.

## Qué queda después

El método deja material reutilizable, y ahí está buena parte de su valor: `tono.md` (se hace una vez), `experiencia.md` (crece a base de apuntar), las dos plantillas de briefing y `perfiles.md`. A partir del cuarto o quinto artículo, el trabajo de verdad es solo el de las fases 1, 2 y 3.

Y a las cuatro semanas de publicar, Search Console en este orden: veces que aparece, puesto, y clics con el puesto igual. Con grupo de control antes de culpar a nadie.
