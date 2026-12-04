# Una IA que propone y un revisor que decide

**Tema:** un revisor automático que controla lo que propone la inteligencia artificial antes de que una planta industrial obedezca.

**Modalidad:** artículo científico. **Carrera:** Ingeniería de Software. **Autor:** Diogo Alejandro Vela Macias. **Tutor:** Ing. Alex Ricaurte.

---

## En una frase

Queremos que la inteligencia artificial pueda ayudar a operar una planta industrial sin que pueda, por sí sola, dar una orden peligrosa.

---

## El problema que se va a corregir

En una planta industrial hay una bomba, un tanque y unas tuberías. Los programas de inteligencia artificial ya son capaces de leer lo que está pasando y escribir una recomendación, por ejemplo: *"sube la bomba a 45"*.

El problema no es que la IA se equivoque de vez en cuando. El problema es que **hoy, entre lo que la IA escribe y la máquina que obedece, no hay nada que revise**. Si la recomendación llega a la máquina, se ejecuta.

La máquina no se pregunta si el número tiene sentido. Recibe un número y lo aplica. Y la IA no sabe si la tubería aguanta, porque nadie se lo dijo: solo leyó números y escribió una frase que suena razonable.

Esto pasa por tres razones sencillas:

1. **La comunicación industrial solo mueve números, sin significado.** Para el sistema, "45" puede ser velocidad, temperatura o presión. Nadie lo aclara.
2. **La IA escribe texto creíble, no hechos comprobados.** Una respuesta bien redactada puede ser físicamente imposible.
3. **Hoy nadie mide si revisar sirve.** Sin una comparación, no hay forma de demostrar que el revisor aporta algo.

Lo que se corrige es eso: **poner un revisor entre la IA y la máquina, y demostrar con números que sirve.**

---

## Un ejemplo que se entiende

Imaginemos una estación de bombeo: un tanque medio vacío, una bomba que gira a 30 y una tubería que aguanta hasta 8 de presión.

**Caso 1.** La IA propone subir la bomba a **45**.
Suena bien: el tanque está bajo, hay que bombear más. Pero en esta planta, a 45 la bomba entrega **9,1** de presión, y la tubería aguanta 8. La tubería se rompe.
→ El revisor lo **rechaza**.

**Caso 2.** La IA propone subir a **39**.
Está dentro de lo permitido (el máximo es 40) y la presión sería segura. Pero por encima de 38 la norma de la planta exige que lo apruebe un supervisor, y quien pide es un operador.
→ El revisor **no lo rechaza ni lo aprueba: lo manda a una persona**.

**Caso 3.** La IA propone subir a **35**.
Está dentro de los límites, la presión esperada ronda 7,0 y no hace falta autorización especial.
→ El revisor lo **aprueba y la bomba sube**. La presión efectivamente pasó de 5,8 a 7,1, como estaba previsto.

Los tres casos son reales: ya se ejecutaron en el prototipo. El ejemplo muestra lo que buscamos: **la IA puede proponer lo que quiera; la decisión la toma un programa con reglas escritas, y esas reglas las puede leer un profesor, un técnico o un jurado.**

---

## Qué se propone exactamente

Tres pasos, siempre en el mismo orden:

1. **La IA propone.** Recibe el estado de la planta y escribe qué haría, en un formato fijo y ordenado.
2. **El revisor decide.** Un programa con reglas fijas compara la propuesta con lo que existe, los límites de cada control y el estado actual. Da siempre el mismo resultado ante la misma situación.
3. **La máquina obedece solo si hubo aprobación.** Si no, no se mueve nada. Y todo queda escrito en un historial que no se puede alterar sin que se note.

El revisor tiene tres respuestas posibles: **permitir**, **rechazar** o **mandar a una persona**. Nunca "más o menos".

---

## Los objetivos

**General.** Comprobar, con una comparación medida, si poner ese revisor reduce las órdenes peligrosas que llegan a la planta.

**Específicos.**

1. Definir qué hay que revisar y con qué criterios, para una planta industrial pequeña.
2. Ordenar y documentar el programa que ya existe, para que sirva de base a la comparación.
3. Construir la versión **sin** revisor, para poder comparar las dos.
4. Medir ambas versiones y reportar los resultados en el artículo.

---

## Qué papel juega la IA

Una idea simple: **la IA propone, el programa decide, la máquina obedece.**

Es como un practicante que escribe en un papel "yo subiría la bomba a 45" y se lo pasa a un supervisor con el reglamento en la mano. El practicante puede equivocarse; el supervisor firma o rechaza. El practicante nunca toca la máquina.

Tres consecuencias que importan para la factibilidad:

- **No se entrena ninguna IA.** Se usa un servicio que ya existe, igual que cuando uno escribe en un chat. No hace falta comprar equipo potente ni reunir datos.
- **No se modifica la IA.** Su comportamiento impredecible es justamente lo que el revisor tiene que absorber.
- **La IA nunca tiene acceso directo.** No puede escribir en la planta aunque quiera; solo puede entregar una propuesta por escrito.

---

## Las tecnologías que se van a usar

| Qué se usa | Para qué | Por qué no complica el proyecto |
|---|---|---|
| **Python** | Es el lenguaje del programa completo | Ya está escrito y funcionando; es gratuito |
| **Simulador de Modbus/TCP** | Es una copia de la planta que corre en la computadora | No hacen falta máquinas reales ni permiso de una fábrica |
| **Un archivo de texto ordenado (JSON)** | Lista los 3 controles que existen, sus límites y quién puede tocarlos | Se abre y se corrige a mano; lo entiende cualquiera |
| **Servicio de IA por internet** | Genera las propuestas | No se entrena nada; se usa como un chat |
| **pytest** | 44 pruebas automáticas | Comprueban solas que el revisor no se equivoque |
| **matplotlib** | Las gráficas del artículo | Gratuito |

Modbus/TCP es simplemente la forma en que las máquinas industriales se hablan entre ellas. Es un idioma viejo y sencillo: mueve números, pero no dice qué significan.

---

## Cómo se va a demostrar que funciona

Se toma **la misma escena** y se ejecuta de dos maneras:

- **Sin revisor:** la propuesta de la IA se escribe directo en la planta.
- **Con revisor:** la propuesta pasa primero por el revisor.

Son **6 escenas distintas, repetidas 10 veces cada una, en las dos versiones: 120 ejecuciones.** Para las dos versiones se usan exactamente las mismas propuestas guardadas, de modo que la única diferencia sea el revisor.

Se cuenta, en cada versión: cuántas órdenes peligrosas pasaron, cuántas órdenes correctas se admitieron, cuánto tardó la decisión y si el revisor respondió siempre igual ante la misma situación.

---

## Lo que ya está hecho

Esto no empieza de cero, y eso es lo que hace el tema viable:

- El programa **ya existe y funciona**: lee la planta, recibe la propuesta, decide, ejecuta y deja registro.
- **44 pruebas automáticas** pasan sin errores.
- Ya se hicieron **15 ejecuciones de prueba** y las 15 dieron el resultado esperado.
- El revisor decidió en **menos de una milésima de segundo** en todos los casos.
- El historial de lo ocurrido quedó **encadenado**, de modo que si alguien cambia un dato se nota.
- Los límites de la planta no se copiaron de un manual: se **midieron en el simulador**. Por eso el máximo es 40 y no 45.

Lo que falta, y es el trabajo de titulación, es **la versión sin revisor y la comparación medida**. Es decir: la evidencia, no el programa.

---

## Lo que NO se va a hacer

Decirlo también es parte de la propuesta:

- No se conecta a ninguna planta real ni a una fábrica.
- No se certifica la seguridad de ninguna instalación.
- No se entrena ni se ajusta ningún modelo de IA.
- No se controla un proceso en tiempo real.
- No se prometen ahorros ni reducción de accidentes: solo resultados del experimento.

Todo se prueba con datos inventados y una planta simulada.

---

## Tiempo y costo

**12 semanas**, del 17 de noviembre de 2026 al 8 de febrero de 2027, con actividades definidas semana por semana y carga reducida en festividades.

**Costo:** entre 0 y 20 dólares. Se usa un computador personal y herramientas gratuitas. El proyecto es autofinanciado.

---

## Por qué es factible

1. **El programa ya está hecho.** El esfuerzo se concentra en medir y escribir, no en construir.
2. **No hacen falta máquinas.** Todo ocurre en una simulación en la computadora.
3. **No hace falta entrenar IA.** Se usa un servicio existente, con un costo de centavos.
4. **El alcance es pequeño y cerrado.** 3 controles, 6 escenas, 120 ejecuciones.
5. **Los límites de la planta están medidos.** No se depende de datos de una empresa.
6. **El producto final es el artículo científico**, que es la modalidad de titulación elegida.
