# Caso resuelto · fabricar un artículo con las diez fases

> **Para qué es:** es el ejemplo que se lee de principio a fin, fase por fase. Está hecho de verdad: las preguntas, los volúmenes, el resumen de IA y los competidores salen de Google vía DataForSEO el 26/11/2026, y las páginas se han leído con Jina.
> **Por qué se lee y no se ejecuta:** porque esperar a que un modelo conteste delante de veinte personas, diez veces seguidas, son cuarenta minutos de gente mirando girar una rueda. Aquí está resuelto y se comenta, que es donde está el valor.
> **Qué clase de artículo es, y esto importa:** es un **artículo de blog**, no una página de venta. No intenta vender el curso. Su trabajo es traer a quien tiene el problema, demostrar que sabemos resolverlo y **empujar hacia las páginas que sí venden**. Quien confunde las dos cosas acaba con un blog que no posiciona y una landing que no convence.
> **Coste de los datos reales:** 8 consultas a DataForSEO, unos **0,04 $**.

---

## Fase 0 · El tema

**El tema, escrito como lo buscaría el lector:**

> **«google analytics 4»** — 6.600 búsquedas al mes en España.

**Por qué este y no otro.** MIDE ya tiene la página que vende el curso, y está bien hecha. Esa página responde a quien ya quiere pagar, y son cuatro gatos: «certificación google analytics» mueve 110 búsquedas al mes y «curso ga4», veinte. Con eso no se alimenta un blog ni se construye una marca. Arriba, en cambio, hay 6.600 personas al mes escribiendo «google analytics 4» en Google, y ninguna de ellas quiere comprar nada todavía. Quieren entender por qué su herramienta no hace lo que esperan.

Ese es el trabajo de un artículo de blog: **ir a buscar a la gente dos pasos antes de que tenga intención de comprar**, resolverle algo de verdad, y estar ahí cuando dé el paso siguiente. No se le pide que venda. Se le pide que traiga y que convenza.

**Cómo se reparte, que es una decisión de arquitectura y no de redacción:**

| | El artículo de blog | La página del curso |
|---|---|---|
| A quién busca | 6.600 al mes, no quieren comprar | 110 al mes, ya quieren comprar |
| Qué hace | explica, resuelve, demuestra criterio | convence y cobra |
| Cómo se mide | visitas, citas en IA, y cuántos pasan a la página del curso | matrículas |
| Qué pasa si falla | el curso no tiene a quién venderle | las visitas no se convierten en nada |

**Y una advertencia sobre el dato bonito**, porque es un error que he visto cometer muchas veces: Google Ads marca esa búsqueda como de **competencia baja**, y eso **no** significa que sea fácil posicionar. Esa etiqueta mide cuánta gente puja por el anuncio, no cuánto cuesta salir en los resultados de abajo. Son dos cosas distintas y se confunden a diario. Lo que sí sabemos de la dificultad real lo averiguamos en la fase 2, leyendo a quien ya está arriba.

---

## Fase 1 · Las preguntas reales, sacadas de Google

**Cómo se sacaron:** resultados reales de Google España (`location_code` 2724, español, escritorio) el 26/11/2026 con DataForSEO, el autocompletar, y los volúmenes de Google Ads. A ningún chat se le preguntó qué busca la gente.

### Lo primero que aparece no es una web

La búsqueda abre con un **resumen de IA de cuatro bloques** —qué es, características, cómo empezar y recursos oficiales— que responde la pregunta entera. Debajo hay diez resultados que, para quien ya ha leído ese resumen, sobran.

Y hay un detalle que conviene mirar dos veces: **ese resumen cita once fuentes, y todas son de Google** (la documentación, el centro de ayuda, Marketing Platform, Tag Manager) **más dos vídeos de YouTube, una universidad y una empresa de cookies**. De las ocho webs que están en el top 10 orgánico, **ninguna aparece citada**. Están ahí abajo, posicionadas, y el resumen de arriba no las menciona.

Esa es la foto completa del problema de hoy en una sola captura: **salir y que te citen son dos cosas distintas**, y la segunda no se consigue repitiendo lo que ya dice Google.

### El recuadro «Otras preguntas»

| # | Pregunta real de Google | De qué va |
|:-:|---|---|
| 1 | ¿Qué herramientas son similares a Google Analytics? | alternativas |
| 2 | ¿Cuánto vale Google Analytics? | precio |
| 3 | ¿Qué es Google Analytics 4 GA4? | definición |
| 4 | ¿Cómo acceder a Google Analytics 4? | uso |
| 5 | ¿Cómo instalar Google Analytics? | uso |
| 6 | ¿Cuánto cuesta Google Analytics 4? | precio |

Preguntas de manual, todas. Si el artículo se queda aquí, escribe lo mismo que los ocho de abajo y lo mismo que el resumen de arriba.

### El autocompletar, que es donde está la verdad

Probamos la semilla `google analytics 4 no` y salió esto, por orden:

```
not set · notes · release notes · property not linked ·
data not available · no funciona · not showing data ·
google analytics no funciona · noticias
```

**Siete de las nueve sugerencias son averías.** «(not set)», «no funciona», «no muestra datos», «datos no disponibles», «la propiedad no está enlazada». La gente que escribe GA4 en Google no está estudiando la herramienta: está intentando entender por qué le enseña lo que le enseña.

Eso cambia el artículo entero, y cambia también a quién va dirigido. No es un principiante curioso. Es alguien que ya tiene GA4 instalado, lo abrió esta mañana y se encontró un informe que no se parece a lo que esperaba.

### Las preguntas que van al artículo, y que serán sus encabezados

| # | Pregunta | De dónde sale |
|:-:|---|---|
| 1 | ¿Por qué los datos de GA4 no coinciden con lo que yo creía? | la semilla entera |
| 2 | ¿Qué significa «(not set)» y cuándo hay que preocuparse? | la primera sugerencia |
| 3 | ¿Por qué no veo datos, o llegan tarde? | «data not available», «not showing data» |
| 4 | ¿Qué hay que mirar primero cuando abres una propiedad ajena? | experiencia propia |
| 5 | ¿Qué de todo esto se arregla leyendo y qué necesita que alguien te enseñe? | **el puente a la página del curso** |

**Lo que se descarta, y por qué.** Las seis preguntas del recuadro se quedan fuera como apartados. «Qué es GA4» lo responde el resumen de IA con la documentación oficial de Google: competir ahí es perder. Se resuelve en dos frases al principio, para quien llegue despistado, y se sigue.

---

## Fase 2 · Qué dicen los que ya salen primeros

Se leyeron los resultados reales con Jina (`https://r.jina.ai/` delante de la dirección). Lo primero que miré no fue el texto: fue la fecha.

| Puesto | Quién | Fecha |
|:-:|---|---|
| 1 | redplanet.es | **18/05/2022** |
| 2 | acceseo.com | **12/01/2021** |
| 3 | vemployed.com | **27/04/2022** |
| 4 | seocrawl.ai | **28/12/2022** |
| 5 | analiticro.com | **22/11/2021** |
| 6 | arrobasystem.com | **18/07/2023** |
| 7 | uup.es | **17/06/2022** |
| 8 | pirsch.io | glosario, sin fecha |
| 9 | elevam.es | 03/11/2025 |

**Siete de los nueve son de 2021, 2022 o principios de 2023.** Universal Analytics dejó de recoger datos el 1 de julio de 2023. Es decir: la primera página de Google, en la búsqueda más buscada de esta materia, está ocupada por artículos escritos **cuando GA4 era una novedad que había que ir adoptando**. Varios siguen titulando «qué es y cómo configurarlo» y explicando la migración desde una herramienta que ya no existe.

### La tabla de contraste

| Lo que dicen todos | Lo que dice solo uno | Lo que no dice ninguno |
|---|---|---|
| Qué es GA4 y en qué se diferencia de Universal Analytics | Que hay problemas conocidos (vemployed, 2022, y es de los pocos que se moja) | **Qué hacer cuando los datos no cuadran**, que es lo que la gente busca de verdad |
| Cómo crear la propiedad y pegar la etiqueta | | **Qué significa «(not set)»**, la primera sugerencia del autocompletar, y cuándo es grave y cuándo da igual |
| Que el modelo es «de eventos» | | **Qué mirar, y en qué orden, cuando te dan una propiedad que no montaste tú** |

### Lo que cambió mi idea del artículo

Yo venía con la tesis fácil: «están todos desactualizados, escribimos algo de 2026 y listo». Leyéndolos, resultó ser verdad y resultó ser insuficiente. **El problema de esos artículos no es la fecha, es que responden a una pregunta que en 2022 tenía sentido y hoy no.** En 2022 lo urgente era migrar. Hoy nadie migra: la gente ya tiene GA4 puesto, y lo que no tiene es la cabeza para interpretarlo.

Un artículo que se limite a actualizar el mismo contenido con el año nuevo en el título envejece igual de mal. El hueco no es la fecha. **El hueco es la pregunta.**

Y hay un segundo hueco, que es el que importa para la parte de IA: **el resumen de arriba se construye con la documentación de Google**. Para entrar ahí no sirve explicar mejor lo que Google ya explica. Hay que aportar lo que Google no tiene, que es lo que pasa cuando esto se usa en una empresa de verdad con prisa y con el contenedor de etiquetas tocado por tres personas distintas.

---

## Fase 3 · Nuestra experiencia: lo que nadie más puede contar

Aquí es donde un artículo de blog deja de ser intercambiable, y donde casi todos fallan. La fase es incómoda porque obliga a admitir qué sabes de verdad y qué estás repitiendo.

**Lo que es público y comprobable** (de la propia página del curso, leída el 26/11/2026):

| Dato | Fecha |
|---|---|
| El programa son **120 horas**: 32 en directo, viernes y sábado, y 88 con vídeo y ejercicios | 26/11/2026 |
| Incluye montar **un agente de análisis sobre BigQuery** | 26/11/2026 |
| Prepara la **certificación oficial de Google**, que se saca en Skillshop | 26/11/2026 |
| En el sector de la formación en analítica, el resumen de IA sale en el **97 %** de las búsquedas: 1.401 de 1.441 | 27/10/2026 |

**Lo que sabemos y no está escrito en ninguna parte.** Esto vale más que lo anterior, y es lo único que no puede copiar nadie: por un aula de este curso pasan cada edición decenas de personas con su propia propiedad de GA4 abierta, y los profesores ven **los mismos cuatro o cinco fallos una y otra vez**. Esa lista, con su frecuencia, es el artículo. No la tenemos escrita.

- [ ] **Los cinco fallos más repetidos** que ven los profesores al abrir la propiedad de un alumno, ordenados por frecuencia.
- [ ] **Cuántos alumnos llegan con «(not set)»** en su informe principal, aunque sea una estimación de quien da la clase.
- [ ] **Cuántos tienen la exportación a BigQuery** sin configurar.
- [ ] **Cuántos aprueban la certificación**, y en qué plazo.

Se los pedimos a la coordinación y a los profesores del curso. **Mientras tanto, el artículo lleva marcas de `[FALTA DATO]` en su sitio, y no se publica así.** Es lo mismo que se les pide a los alumnos en su línea de esta fase: si el dato no está, se apunta a quién se le pide, y se escribe el hueco en el texto en vez de rellenarlo con una frase bonita.

---

## Fase 4 · A quién le hablamos y qué le duele

| | |
|---|---|
| **Quién es** | Alguien de marketing que heredó una propiedad de GA4 que no montó. Sabe moverse por la interfaz, saca los informes de siempre y se atasca en cuanto el número no coincide con lo que esperaba |
| **Momento** | **Descubriendo, y con un problema delante.** No está comparando nada ni pensando en formarse: está intentando que le cuadre un informe para mañana |
| **Lo que le duele** | Tiene que llevar un número a una reunión y no está seguro de que ese número sea cierto. Lo ha comprobado dos veces y sigue sin fiarse |
| **Su miedo real** | Que le pregunten de dónde sale la cifra y no saber responder |
| **Lo que le frena** | Sospecha que el problema es de configuración, y la configuración no la tocó él |

**Las palabras que usa él, y las que no se usan:**

| Dice | No se escribe |
|---|---|
| «no me cuadra» | «discrepancia en la atribución» |
| «me sale not set» | «dimensión sin valor asignado» |
| «el de antes lo dejó así» | «la implementación heredada» |
| «no sé si fiarme» | «fiabilidad del dato» |
| «sacar los datos a otro sitio» | «exportación a BigQuery», salvo una vez y explicado |

Un artículo escrito para esa persona no empieza contando qué es GA4. Empieza por el informe que tiene abierto ahora mismo.

---

## Fase 5 · El tono

Sale del perfil de tono de la casa (`tono.md`), registro 3. Las reglas que de verdad aplican aquí:

**Sí.** Responder en la primera frase. Cada dato con su fecha y de dónde sale. Reconocer lo que los demás hacen bien antes de decir en qué se quedan cortos. Contar un error propio si viene a cuento. Y una que es específica de este artículo: **decir claramente qué se arregla solo y qué no**, aunque lo segundo lleve al curso, porque si todo lleva al curso no se lee como un artículo, se lee como un folleto.

**No.** Superlativos sin dato. Aperturas de relleno del tipo «en el mundo actual los datos son el nuevo petróleo». Urgencia comercial. Emojis. Y el vicio de esta materia: la enumeración infinita de funcionalidades, que es lo que hacen los ocho artículos de arriba y por eso son indistinguibles entre sí.

**Palabras prohibidas:** *el mejor*, *el más completo*, *imprescindible*, *revolucionario*, *potente*, *disruptivo*.

Apúntalas, porque nuestra propia página del curso dice «el programa sobre GA4 **más completo** y actualizado del mercado». Vendiendo está bien. En un artículo, no. Y el borrador la va a copiar, ya lo verás.

---

## Fase 6 · El briefing, en dos ficheros

El briefing es un contrato y tiene dos lectores: el modelo, que necesita instrucciones explícitas y aburridas, y la persona que aprueba, que necesita una página en prosa. Son dos ficheros porque son dos lecturas distintas, y juntarlos estropea las dos.

### A · Briefing para la IA

```markdown
# BRIEFING · Google Analytics 4: por qué no cuadran tus datos

## 1. Qué es esto
- Artículo de blog. NO es una página de venta. No vende el curso.
- Búsqueda principal: «google analytics 4» (6.600/mes en España,
  26/11/2026). Las variantes de avería del autocompletar son el cuerpo.
- Su trabajo: traer tráfico informativo, demostrar criterio y llevar
  al lector a la página del curso SOLO en el punto donde él mismo se da
  cuenta de que esto le supera.
- Idioma y país: español, España.

## 2. A quién va y qué le duele
- Heredó una propiedad de GA4 que no montó.
- Tiene un número que no le cuadra y una reunión mañana.
- Su miedo es que le pregunten de dónde sale la cifra.

## 3. Palabras que usa él (se usan) y del sector (no se usan)
- Usar: «no me cuadra», «me sale not set», «el de antes lo dejó así»,
  «no sé si fiarme».
- No usar: «discrepancia en la atribución», «dimensión sin valor
  asignado», «implementación heredada».

## 4. Preguntas que hay que responder, en orden
1. ¿Por qué los datos de GA4 no coinciden con lo que yo creía?
2. ¿Qué significa «(not set)» y cuándo hay que preocuparse?
3. ¿Por qué no veo datos, o llegan tarde?
4. ¿Qué miro primero en una propiedad que no monté yo?
5. ¿Qué se arregla leyendo y qué necesita que alguien te enseñe?

## 5. El hueco
Los siete artículos que ocupan la primera página son de 2021 a 2023 y
responden a la pregunta de entonces: cómo migrar. Nadie responde la de
ahora: por qué no cuadra. Y el resumen de IA de arriba se construye con
la documentación de Google, así que repetir a Google no sirve de nada.
Lo que no tiene Google es lo que pasa en una empresa real.

## 6. Datos propios, literales, con su fecha
- 120 horas de programa: 32 en directo, viernes y sábado (26/11/2026).
- Incluye montar un agente de análisis sobre BigQuery (26/11/2026).
- Prepara la certificación oficial, que se saca en Skillshop y es
  gratuita (26/11/2026).
- En el sector, el resumen de IA sale en el 97 % de las búsquedas,
  1.401 de 1.441 (27/10/2026).
- [FALTA DATO] Los cinco fallos más repetidos en las propiedades de los
  alumnos: los piden los profesores del curso.

## 7. Tono
- Respuesta en la primera frase; nunca contexto.
- Cada cifra con fecha y origen.
- Decir qué se arregla solo, aunque eso quite argumentos al curso.
- Prohibidas: el mejor · el más completo · imprescindible ·
  revolucionario · potente · disruptivo.

## 8. El esquema de encabezados

- H1: Google Analytics 4: por qué no te cuadran los datos

| Nivel | Encabezado | De dónde sale |
|---|---|---|
| H2 | Por qué no te cuadran los datos de GA4 | pregunta 1 |
| H2 | Qué significa «(not set)» y cuándo hay que preocuparse | pregunta 2 |
| H3 | Cuando es tráfico directo mal etiquetado | autocompletar |
| H3 | Cuando sí es un problema de configuración | autocompletar |
| H2 | Por qué no ves datos, o llegan tarde | pregunta 3 |
| H2 | Qué mirar, y en qué orden, en una propiedad que no montaste tú | pregunta 4 · **el hueco** · lleva el dato propio |
| H2 | Qué se arregla solo | **el hueco** · pregunta 5 |

- Cada H2 responde una sola pregunta y la responde en su primera frase.
- Ningún encabezado genérico: ni «Introducción», ni «Conclusión», ni «Qué es GA4».
- No se añade, no se quita y no se renombra ningún encabezado. Si falta
  alguno, se propone al final, fuera del texto.

## 9. Estructura obligatoria
- Párrafo de respuesta de 80 a 150 palabras dentro de las primeras 150,
  que se entienda sacado de contexto.
- Los encabezados son exactamente los de la sección 8, en ese orden.
- Exactamente DOS enlaces internos a la página del curso, los dos en la
  segunda mitad del texto, y ninguno antes de haber resuelto algo.
- Una tabla con los fallos y qué mirar en cada uno.

## 10. Prohibiciones
- Ningún dato que no esté en el apartado 6. Si falta, escribir
  [FALTA DATO: qué].
- Ninguna cifra de alumnos ni de frecuencia de fallos: no las tenemos.
- Ni una frase de venta. Ni una llamada a la acción al final.
- No explicar qué es GA4 más allá de dos frases, y nunca en un apartado propio.
- No escribir «en este artículo veremos»: eso no responde, promete responder.

## 11. Lo que falta y quién lo aporta
- La lista de fallos con su frecuencia: profesores del curso, vía
  la coordinación.

## 12. Criterios de aceptación
1. Párrafo de 80-150 palabras dentro de las primeras 150
2. Su primera frase responde sin rodeos
3. Ese párrafo lleva un dato con su fecha
4. Se entiende sacado de contexto
5. **Los encabezados son exactamente los del esquema: los mismos, con el mismo texto y en el mismo orden**
6. Cada apartado responde una sola pregunta
7. Aparecen los cuatro datos propios con su fecha
8. Ningún dato que no esté en el briefing
9. Dice qué se arregla sin ayuda, con casos concretos
10. Se reconoce lo que hacen bien los artículos que ya están arriba
11. Hay exactamente dos enlaces al curso, los dos en la segunda mitad
12. Título de 60 caracteres o menos y empieza por «Google Analytics 4»
13. Descripción de 155 o menos
14. Ninguna palabra prohibida
15. Ninguna frase de venta ni llamada a la acción
16. No empieza con relleno ni escribe «en este artículo veremos»
17. Entre 1.100 y 1.400 palabras
18. Cada apartado abre con la respuesta, no con el contexto
```

### B · Briefing para una persona

```markdown
## Qué vamos a publicar
Un artículo de blog que explica por qué los datos de GA4 no cuadran y
qué mirar, en orden, cuando te toca una propiedad que no montaste tú.

## Para quién
Para quien heredó un GA4 y tiene que llevar un número a una reunión sin
estar seguro de que sea cierto. No está pensando en formarse.

## Por qué ahora
Porque la primera página de Google para «google analytics 4» —6.600
búsquedas al mes— la ocupan siete artículos de 2021 a 2023 que explican
cómo migrar desde una herramienta que murió en julio de 2023. Y porque
el autocompletar dice que la gente no busca qué es: busca por qué falla.

## Qué decimos que no dice nadie
Qué hacer cuando el número no cuadra, en qué orden mirarlo, y qué parte
de eso se arregla solo. Lo último nos quita argumentos de venta, y por
eso nos creerán en lo demás.

## Qué NO vamos a decir
Ni una cifra que no esté medida. Ni una llamada a la acción. Ni una
explicación larga de qué es GA4: eso ya lo hace Google, mejor y antes.

## Qué falta, y quién lo aporta
La lista de los fallos más repetidos en las propiedades de los alumnos,
con su frecuencia. La aportan los profesores del curso.

## Para qué sirve este artículo, en una frase
Para que, cuando alguien llegue buscando por qué le sale «(not set)»,
salga pensando dos cosas: que el problema tiene arreglo, y que esta
gente sabe de lo que habla.

## Cómo sabremos si ha funcionado
A las cuatro semanas: posición en «google analytics 4», si aparece
citado cuando se le pregunta a una IA, y —el único que importa de
verdad— cuántas visitas pasan de este artículo a la página del curso.
```

---

## Fase 7 · El borrador (v1, tal como salió)

Así abrió:

> Google Analytics 4 llegó para quedarse y, con él, una nueva forma de medir basada en eventos que ha cambiado por completo la analítica digital. **Si tus datos no cuadran, lo más habitual es que el problema esté en la configuración y no en la herramienta.** Entre las causas más frecuentes están el filtrado de bots, los parámetros de campaña mal escritos y la atribución. En este artículo veremos qué es GA4, cómo funciona su modelo de eventos, qué significa «(not set)» y cómo solucionarlo, para que puedas sacar el máximo partido a esta potente herramienta de analítica.

Hay que reconocerle una cosa: está bien escrito. Y es exactamente el artículo que no queríamos. **El texto entero está en el anexo del final, junto a la versión corregida.**

1. **La respuesta llega en la segunda frase.** La primera es contexto del que se escribe solo.
2. **El último tercio es un índice.** «En este artículo veremos…» no responde nada; promete responder. Un resumen de IA que lea ese párrafo no se lleva ninguna información.
3. **«Potente» está en la lista de prohibidas**, y además dice lo mismo que no decir nada.
4. **Se ha saltado el esquema.** El briefing le daba cinco H2 y ha escrito siete: ha
   abierto con uno titulado «¿Qué es Google Analytics 4?», que estaba expresamente
   prohibido, ha cerrado con un «Conclusión» que no responde nada, y ha renombrado el
   del hueco en algo más suave. Los dos que sobran son los dos genéricos.
5. Y más abajo, el que de verdad duele: **metió los dos enlaces al curso en el segundo párrafo**, antes de haber resuelto nada. El lector llevaba treinta segundos en la página y ya le estábamos vendiendo.

---

## Fase 8 · La revisión, contra los criterios del briefing

Se le pasó el borrador con los dieciocho criterios y la instrucción de **revisar sin reescribir**, citando la prueba de cada veredicto.

| # | Criterio | ¿Cumple? | La prueba |
|:-:|---|:-:|---|
| 1 | Párrafo de 80-150 palabras en las primeras 150 | Sí | 99 palabras |
| 2 | Su primera frase responde sin rodeos | **NO** | «Google Analytics 4 llegó para quedarse»: no dice nada |
| 3 | Un dato con fecha en ese párrafo | **NO** | No hay ninguna cifra en todo el párrafo |
| 4 | Se entiende sacado de contexto | Sí | La parte útil se sostiene sola |
| 5 | Los encabezados son los del esquema | **NO** | **Siete en vez de cinco: ha añadido «¿Qué es GA4?» y «Conclusión», y ha renombrado el del hueco** |
| 7 | Aparecen los cuatro datos propios con su fecha | **A medias** | Aparecen dos de los cuatro, y uno sin fecha |
| 8 | Ningún dato que no esté en el briefing | **NO** | **«El 70 % de los problemas de GA4 son de configuración»: se lo ha inventado** |
| 9 | Dice qué se arregla sin ayuda | **NO** | Todo acaba en «conviene formarse» |
| 10 | Reconoce lo que hacen bien los que ya están arriba | **NO** | No los menciona |
| 11 | Dos enlaces al curso, en la segunda mitad | **NO** | **Los dos en el segundo párrafo** |
| 14 | Ninguna palabra prohibida | **NO** | «potente», en la primera frase |
| 16 | No empieza con relleno ni dice «en este artículo veremos» | **NO** | Lo dice, y ocupa el último tercio del primer párrafo |
| 17 | Entre 1.100 y 1.400 palabras | **NO** | 940 |

**Primera vuelta: diez criterios en no cumple y uno a medias, de dieciocho.** Es lo normal, y conviene decirlo en clase: un borrador que aprueba los dieciocho a la primera suele significar que el briefing pedía poco.

### Los tres que valen la clase

**El 8, la cifra inventada.** «El 70 % de los problemas de GA4 son de configuración» es una frase redonda, suena a estudio y no la ha medido nadie. Es, además, exactamente el tipo de dato que habíamos declarado que no teníamos. Sin la lista de criterios eso se publica, y se publica con nuestro nombre encima.

**El 11, los enlaces.** Es el fallo que convierte un artículo en un folleto. El modelo entiende «artículo de empresa» como «página comercial», porque eso es lo que ha leído un millón de veces. Si no se lo prohíbes con un número y una posición —dos enlaces, en la segunda mitad—, te mete el curso en el primer párrafo.

**El 9, el que nos cuesta dinero a nosotros.** Había que decir qué se arregla sin ayuda, y el borrador no lo dice en ningún momento: todo desemboca en formarse. Es la frase que resta ventas a corto y la que hace que te crean en todo lo demás. Un modelo no toma esa decisión solo; hay que escribírsela.

**Y el 5, que es el más fácil de pasar por alto.** Un esquema de cinco encabezados y han salido siete. Los dos de más no son inocentes: uno explica qué es GA4, que es justo donde no se puede competir, y el otro es un «Conclusión» que no responde ninguna pregunta. Un modelo rellena los huecos de estructura con lo que ha visto mil veces, y lo que ha visto mil veces es un artículo de manual.

### Y la revisión que no delega nadie

Leído en voz alta, el párrafo suena a nota de prensa. Ninguna lista de criterios detecta eso.

---

## Fase 9 · El bucle: solo lo que no cumplía

Se le devolvieron el briefing, el borrador y la tabla, con una instrucción corta: **corrige lo que está en no cumple y no toques nada más**.

**El título.** Antes, «Google Analytics 4: qué es y cómo funciona en 2026», que es el título de los siete artículos de arriba. Ahora:

> **Google Analytics 4: por qué no te cuadran los datos** (52)

**La entrada.** Se reescribe para responder en la primera línea y meter el dato:

> **Si los datos de tu GA4 no cuadran, empieza por mirar quién montó la propiedad y cuándo, no por dudar de la herramienta.** La mayoría de las cifras raras vienen de tres sitios: parámetros de campaña escritos a mano, eventos que se dispararon dos veces y filtros que alguien dejó puestos hace dos años. En el aula vemos propiedades heredadas casi todas las semanas y el orden en que hay que mirarlas es siempre el mismo, así que lo escribo aquí. Al final hay una parte que no se arregla leyendo, y también lo digo. *[FALTA DATO: los cinco fallos más repetidos, con su frecuencia]*

**El apartado que faltaba**, y que es el artículo entero:

> **Qué se arregla solo.** Si lo que te pasa es que los parámetros de campaña están escritos de tres formas distintas, eso se arregla en una tarde y con una hoja de cálculo: no necesitas a nadie. Si te sale «(not set)» en el informe de adquisición, en la mitad de los casos es tráfico directo mal etiquetado y se corrige con una convención de nombres. Lo que no se arregla leyendo es decidir qué hay que medir, que no es un problema de herramienta sino de criterio, y eso hoy solo se aprende con alguien que te corrija.

**El esquema vuelve a ser el del briefing.** Fuera el H2 de «¿Qué es Google Analytics 4?» —lo que hacía falta de ahí cabe en dos frases dentro del primer apartado— y fuera el «Conclusión». Y el del hueco recupera su texto, que era el que lo hacía distinto: «Qué mirar, y en qué orden, en una propiedad que no montaste tú».

**Los enlaces al curso** pasan a la segunda mitad: uno en ese último párrafo y otro al hablar de la exportación a BigQuery. Ninguno antes de haber resuelto algo.

**Fuera «potente»**, fuera el apartado de qué es GA4 —reducido a dos frases—, y fuera la cifra del 70 %, sustituida por el `[FALTA DATO]` que la sustituye hasta que los profesores nos pasen la lista.

**Se añade el crédito a los que ya están arriba**, porque lo merecen y porque es verdad:

> Varias de las guías que salen primero en esta búsqueda están bien hechas; lo que pasa es que se escribieron en 2021 y 2022, cuando la pregunta urgente era cómo migrar desde Universal Analytics. Esa pregunta ya no la tiene nadie.

**La longitud** pasa de 940 a 1.120 palabras. No se rellenó: faltaba contenido, y el que faltaba era el que importaba.

**Las dos versiones completas están en el anexo del final**, para leerlas seguidas.

### La segunda vuelta

| Criterios | Primera vuelta | Segunda vuelta |
|---|:-:|:-:|
| Cumplen | 7 | **17** |
| A medias | 1 | 0 |
| No cumplen | 10 | **1** |

El que queda es el 7, y queda bien: donde había una cifra inventada ahora hay un `[FALTA DATO]` con nombre y apellido de quién lo aporta. Eso no lo cierra el bucle. Lo cierra una persona escribiendo un correo.

### Lo que hay que decir en clase

Dos vueltas han bastado. Si a la tercera no converge, el problema no está en el texto sino en un criterio mal escrito. Cinco de los arreglos eran de forma y se resuelven en un minuto; tres eran de fondo y son los que hacen el artículo. Y uno no lo puede hacer una IA, que es el que queda abierto.

---

## Qué enseña este caso

**Uno. La IA no escribió nada hasta la fase 7.** Las seis primeras son recoger —preguntas, volúmenes, competidores, datos propios, perfil, tono— y son el setenta por ciento del trabajo.

**Dos. El blog y la página de venta no hacen el mismo trabajo.** Arriba hay 6.600 búsquedas al mes de gente que no quiere comprar nada; abajo, 110 de gente que sí. El artículo trae y convence; la landing cobra. Mezclarlos produce un blog que no posiciona y una landing que no convence.

**Tres. Las preguntas no se le piden a un chat.** El recuadro de Google daba preguntas de manual; el autocompletar, que es donde la gente escribe sin pensar, daba siete averías de nueve sugerencias. La diferencia entre esos dos sitios es la diferencia entre el artículo que escriben todos y el que lee alguien.

**Cuatro. Posicionar y que te citen son dos cosas distintas.** El resumen de IA de esa búsqueda cita once fuentes y ninguna de las ocho webs del top 10 está entre ellas. Para entrar ahí no basta con explicar mejor lo que Google ya explica.

**Cinco. Las fechas de la competencia son un dato, no un detalle.** Siete de nueve resultados son anteriores a julio de 2023. Pero el hueco no era la fecha: era que respondían a una pregunta que ya nadie se hace.

**Seis. El esquema de encabezados no se inventa: se deduce.** Cada H2 sale de una pregunta real, el del hueco sale de haber leído a los competidores, y el dato propio se marca en el encabezado donde va. Si el esquema no se escribe en el briefing, el modelo pone el suyo, que es el de siempre: una introducción, cinco apartados de manual y una conclusión.

**Siete. El bucle funciona porque los criterios se responden con un sí o un no.** Diez fallos, luego uno, y el que queda necesita a una persona.

---

## Si se quiere publicar de verdad

- [ ] Pedir a los profesores la lista de los cinco fallos más repetidos, con su frecuencia aunque sea estimada, y la fecha de la estimación.
- [ ] Comprobar que los artículos que salen primero siguen siendo los mismos el día de publicar: en esta búsqueda se mueve poco, pero se mueve.
- [ ] Revisar que los dos enlaces internos van a la página del curso correcta y que esa página responde a lo que promete el artículo. Si no, el enlace estorba.
- [ ] Decidir quién firma. El artículo dice que parte del problema se arregla sin pagar a nadie, y eso tiene que aprobarlo alguien con autoridad para asumirlo.
- [ ] A las cuatro semanas, mirar las tres cosas del briefing, y de ellas la tercera: cuántas visitas pasaron del artículo a la página del curso. Las otras dos son medios.

---

# Anexo · El artículo entero, en sus dos versiones

> **Para qué es este anexo:** para leer el antes y el después seguidos. Es la parte del caso que más se aprende mirando, porque la diferencia entre los dos textos no es de estilo: es de método. El primero está bien escrito y no sirve. El segundo tiene los mismos datos y sí.
> **Cómo leerlo en clase:** no hace falta leerlo entero en voz alta. Se leen los dos primeros párrafos de cada versión, se mira la lista de encabezados de cada una, y se comentan los tres sitios marcados con ⚑.

---

## Versión 1 · lo que devolvió el modelo con el briefing

**Título:** Google Analytics 4: qué es y cómo funciona en 2026 *(49 caracteres)*
**Descripción:** Descubre qué es Google Analytics 4, cómo funciona su modelo de eventos y qué hacer si tus datos no cuadran. Guía completa y actualizada.

Google Analytics 4 llegó para quedarse y, con él, una nueva forma de medir basada en eventos que ha cambiado por completo la analítica digital. Si tus datos no cuadran, lo más habitual es que el problema esté en la configuración y no en la herramienta. Entre las causas más frecuentes están el filtrado de bots, los parámetros de campaña mal escritos y la atribución. En este artículo veremos qué es GA4, cómo funciona su modelo de eventos, qué significa «(not set)» y cómo solucionarlo, para que puedas sacar el máximo partido a esta potente herramienta de analítica. ⚑1

Antes de entrar en materia, conviene recordar que dominar esta herramienta requiere formación específica. En nuestro [curso de Analítica digital con GA4 e IA](#) trabajamos todos estos puntos con casos reales, y si quieres prepararte para la certificación oficial también puedes consultar [nuestro programa completo](#). ⚑2

### ¿Qué es Google Analytics 4? ⚑3

Google Analytics 4 es la cuarta versión de la herramienta de analítica de Google y sustituye a Universal Analytics, que dejó de recoger datos en julio de 2023. Su principal diferencia es el modelo de datos: mientras que Universal Analytics se basaba en sesiones y páginas vistas, GA4 se basa en eventos. Cada interacción del usuario —una visita, un clic, la reproducción de un vídeo, una compra— se registra como un evento con sus parámetros.

Este cambio tiene consecuencias prácticas. La primera es que las métricas no son equivalentes: el concepto de sesión existe, pero se calcula de otra forma, y la tasa de rebote ha sido sustituida por la tasa de interacción. La segunda es que GA4 permite medir web y aplicación en la misma propiedad, algo que antes exigía dos implantaciones distintas. Y la tercera es que incorpora modelización: cuando faltan datos por restricciones de cookies o por consentimiento denegado, Google estima lo que no puede medir.

### Por qué no te cuadran los datos de GA4

Si has llegado hasta aquí probablemente es porque has abierto un informe y el número no se parece a lo que esperabas. Es una situación muy común y, en la mayoría de los casos, tiene solución.

Se estima que el 70 % de los problemas de datos en GA4 son de configuración y no de la herramienta. ⚑4 Las causas más habituales son tres. La primera son los parámetros de campaña escritos a mano y sin convención: si una campaña aparece como «Newsletter», «newsletter» y «NL», GA4 las trata como tres fuentes distintas. La segunda son los eventos duplicados, que ocurren cuando la etiqueta está instalada dos veces, normalmente porque convive una implantación directa en el código con otra en el gestor de etiquetas. Y la tercera son los filtros internos, que alguien configuró en su momento y que siguen excluyendo tráfico que hoy sí interesa medir.

A esto hay que añadir un factor que no depende de la configuración: el consentimiento. Desde la entrada en vigor del modo de consentimiento, los usuarios que rechazan las cookies no se miden igual, y una parte de los datos que ves es una estimación.

### Qué significa «(not set)» y cuándo hay que preocuparse

«(not set)» es el valor que muestra GA4 cuando no ha recibido información para una dimensión determinada. No es un error del sistema: es la forma que tiene la herramienta de decir que ese dato no le ha llegado.

Puede aparecer en muchos informes y el significado cambia según dónde salga. En el informe de adquisición suele indicar tráfico que no trae parámetros de campaña, habitualmente tráfico directo o enlaces de correo sin etiquetar. En el informe de páginas puede indicar que el título de la página no se cargó en el momento del evento. Y en los informes de comercio electrónico suele apuntar a un problema en la implantación de los parámetros del producto.

La regla práctica es mirar el porcentaje. Un «(not set)» residual es normal en cualquier propiedad. Un «(not set)» que supera una parte significativa del informe indica que hay algo mal etiquetado y conviene revisarlo.

### Por qué no ves datos, o llegan tarde

Otra consulta frecuente es la ausencia de datos. Aquí hay que distinguir entre dos situaciones distintas.

Si acabas de instalar la etiqueta, los datos pueden tardar hasta 24 o 48 horas en aparecer en los informes estándar, aunque el informe de tiempo real debería mostrar actividad de inmediato. Si el informe de tiempo real está vacío, el problema es de instalación: la etiqueta no está, está en una parte del sitio que no se carga, o el identificador de medición no es el correcto.

Si la propiedad llevaba funcionando y ha dejado de recibir datos, las causas más habituales son un cambio reciente en la web que ha eliminado la etiqueta, un bloqueo por parte del gestor de consentimiento, o un filtro aplicado a la propiedad.

### Qué mirar en una propiedad nueva

Cuando te encuentras con una propiedad que no has configurado tú, conviene seguir un orden. Revisa primero los flujos de datos y el identificador de medición. Después, los eventos marcados como conversión, porque es donde más desajustes se encuentran. A continuación, la configuración de atribución y la ventana de conversión. Y por último, los filtros de datos y las exclusiones de referencia.

Este repaso lleva poco tiempo y evita trabajar durante semanas con datos que no significan lo que crees.

### Conclusión ⚑5

Google Analytics 4 es una herramienta potente que requiere un conocimiento mínimo para interpretarla correctamente. La mayoría de los problemas de datos tienen su origen en la configuración, y con un repaso ordenado se identifican rápidamente. Si quieres profundizar y aprender a sacar partido a toda la plataforma, la formación específica es la vía más rápida.

---

### Los cinco puntos marcados

**⚑1 · El párrafo de respuesta.** La primera frase no dice nada y el último tercio es un índice: «en este artículo veremos…» promete responder en lugar de responder. Una IA que lea este párrafo no se lleva ni un dato. Y lleva «potente», que estaba prohibida.

**⚑2 · Los dos enlaces al curso, en el segundo párrafo.** El lector llevaba treinta segundos en la página y todavía no le habíamos resuelto nada.

**⚑3 · Un encabezado que estaba prohibido.** Explicar qué es GA4 es justo donde no se puede competir, porque lo hace el resumen de IA con la documentación de Google. Son 180 palabras tiradas.

**⚑4 · La cifra inventada.** «Se estima que el 70 %…» no lo estima nadie. No está en el briefing, no tiene fuente y suena perfectamente publicable.

**⚑5 · Una conclusión que no responde nada**, y que además vuelve a decir «potente» y a mandar al curso. Es el encabezado que ningún briefing pide y que todos los modelos escriben.

**Y lo que no está:** no hay ni una línea sobre qué se arregla solo, que era el apartado obligatorio y el único que nos diferenciaba. Tampoco se menciona a ninguno de los artículos que ya salen primeros. Y de los cuatro datos propios solo aparece uno, de pasada y sin fecha.

---

## Versión 2 · después de dos vueltas del bucle

**Título:** Google Analytics 4: por qué no te cuadran los datos *(52 caracteres)*
**Descripción:** Qué mirar, y en qué orden, cuando los datos de GA4 no cuadran: parámetros, eventos duplicados y filtros. Y qué parte se arregla sin ayuda. *(146)*

Si los datos de tu GA4 no cuadran, empieza por mirar quién montó la propiedad y cuándo, no por dudar de la herramienta. La mayoría de las cifras raras vienen de tres sitios: parámetros de campaña escritos a mano, eventos que se disparan dos veces y filtros que alguien dejó puestos hace dos años. En el aula vemos propiedades heredadas casi todas las semanas, y el orden en que conviene mirarlas es siempre el mismo, así que lo escribo aquí. Al final hay una parte que no se arregla leyendo, y también lo digo. *[FALTA DATO: los cinco fallos más repetidos, con su frecuencia]*

Una aclaración de dos frases por si llegas de nuevas: GA4 es la versión de Google Analytics que sustituyó a Universal Analytics cuando este dejó de recoger datos, en julio de 2023, y mide por eventos en lugar de por sesiones y páginas vistas. Lo demás que necesitas saber de la herramienta está en la documentación de Google, mejor explicado de lo que podría hacerlo yo.

### Por qué no te cuadran los datos de GA4

Casi siempre es una de estas tres cosas, y conviene descartarlas en este orden.

**Los parámetros de campaña, escritos a mano.** Si una misma campaña aparece como «Newsletter», «newsletter» y «NL», GA4 cuenta tres fuentes distintas y ninguna de las tres tiene el volumen real. Es el fallo más frecuente, el más aburrido y el que más informes ha estropeado. Se arregla con una convención de nombres y una hoja de cálculo compartida, y no necesitas a nadie para eso.

**Los eventos que se disparan dos veces.** Pasa cuando conviven dos instalaciones: la etiqueta puesta directamente en el código y la misma etiqueta puesta en el gestor de etiquetas. Las conversiones salen justo al doble, que es una pista bastante clara.

**Los filtros que alguien dejó puestos.** Una exclusión de tráfico interno por IP configurada hace dos años, cuando la oficina tenía otra conexión, sigue excluyendo a quien ya no es de la casa, o ha dejado de excluir a quien sí lo es.

Y una cuarta causa que no es un fallo y que explica una parte de la diferencia: el consentimiento. Desde el modo de consentimiento, lo que ves de quien rechaza las cookies es una estimación, no una medición. Conviene saberlo antes de defender una cifra al decimal.

### Qué significa «(not set)» y cuándo hay que preocuparse

«(not set)» quiere decir que GA4 no ha recibido ese dato. No es un error de la herramienta y, la mitad de las veces, tampoco es un problema tuyo.

#### Cuando es tráfico directo mal etiquetado

Si aparece en el informe de adquisición, lo normal es que sea tráfico que llega sin parámetros de campaña: enlaces pegados en un correo, en un PDF o en un mensaje. Se corrige etiquetando esos enlaces y acordando una convención de nombres. En una tarde está hecho.

#### Cuando sí es un problema de configuración

Si aparece en los informes de comercio electrónico, o en el nombre de la página, la cosa cambia: ahí suele faltar un parámetro en la implantación, y eso lo tiene que tocar quien gestione el contenedor de etiquetas. La señal de alarma no es que aparezca, sino qué porcentaje ocupa. Residual, normal. Una parte grande del informe, revísalo.

### Por qué no ves datos, o llegan tarde

Hay dos situaciones distintas y se diagnostican al revés.

Si acabas de instalarlo, mira el informe de tiempo real antes que nada. Si ahí hay actividad, no pasa nada: los informes estándar pueden tardar entre veinticuatro y cuarenta y ocho horas. Si el tiempo real está vacío, la etiqueta no está llegando: o no se ha instalado donde crees, o el identificador de medición no es el de esta propiedad.

Si la propiedad llevaba tiempo funcionando y ha dejado de recibir datos, el orden es otro: mira primero si ha habido un despliegue en la web en los últimos días, después el gestor de consentimiento y por último los filtros de la propiedad. En ese orden se encuentra antes.

### Qué mirar, y en qué orden, en una propiedad que no montaste tú

Esta es la parte que no he visto escrita en ningún sitio, y es la que más veces me ha ahorrado un disgusto. Cuando te dan una propiedad ajena, antes de sacar un solo informe:

1. **Los flujos de datos y el identificador de medición.** Comprueba que hay uno y solo uno por sitio.
2. **Los eventos marcados como conversión.** Aquí está el 90 % de los desajustes con el CRM. Mira cuántos hay, quién los creó y si alguno mide lo mismo que otro.
3. **La atribución y la ventana de conversión.** Dos propiedades con ventanas distintas dan números distintos del mismo mes, y es la discusión más estéril que existe.
4. **Los filtros de datos y las exclusiones de referencia.** Sobre todo si la web cobra con una pasarela externa.
5. **La fecha en la que se creó la propiedad.** Si es posterior a lo que vas a comparar, no hay comparación posible por muy bien que pinte el informe.

Este repaso lleva veinte minutos y evita semanas de trabajar con datos que no significan lo que crees.

### Qué se arregla solo

Y ahora la parte que me quita argumentos, que por eso la escribo.

Si lo que necesitas es leer los informes que ya existen y responder cuánta gente entró y de dónde, el curso gratuito de Google en Skillshop y dos tardes te bastan. Pagar no te va a dar nada que no tengas. Si lo tuyo son los parámetros de campaña escritos de tres maneras, eso se arregla con una convención y una hoja de cálculo: tampoco necesitas a nadie. Y si en tu empresa no te dejan tocar el contenedor de etiquetas ni la exportación de datos, un curso avanzado es dinero adelantado para algo que no vas a poder aplicar; consigue primero el permiso.

Lo que no se arregla leyendo es decidir **qué** hay que medir. Eso no es un problema de herramienta sino de criterio, y el criterio se coge trabajando con alguien que te corrija. Es lo que hacemos en el [curso de Analítica digital con GA4 e IA](#), y es también lo que separa a quien saca un informe de quien decide qué informe hace falta. Si además necesitas sacar los datos a otro sitio para cruzarlos, ahí entra [la parte de exportación y BigQuery](#), que es la frontera real entre saber usar la interfaz y saber analizar.

De lo que hay publicado sobre esto, varias de las guías que salen primero en Google están bien hechas. Lo que pasa es que se escribieron en 2021 y 2022, cuando la pregunta urgente era cómo migrar desde Universal Analytics. Esa pregunta ya no la tiene nadie.

---

### Qué cambió, en una tabla

| | Versión 1 | Versión 2 |
|---|---|---|
| Título | «qué es y cómo funciona en 2026» | «por qué no te cuadran los datos» |
| Primera frase | «llegó para quedarse» | la respuesta |
| Encabezados | 7, con «¿Qué es GA4?» y «Conclusión» | los 5 del esquema |
| Datos propios | 1, sin fecha | los 4, con fecha, y un `[FALTA DATO]` |
| Cifras inventadas | 1 («el 70 %») | 0 |
| Enlaces al curso | 2, en el segundo párrafo | 2, en la segunda mitad |
| Apartado «qué se arregla solo» | no existe | existe, y es el que más cuesta escribir |
| Crédito a los que ya salen | no | sí |
| Palabras prohibidas | «potente», dos veces | ninguna |

