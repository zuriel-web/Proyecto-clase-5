# Proyecto · Clase 5 · Rosa comprueba que su asistente responde con el manual y no con lo que supone
### RAG, modelos y alucinaciones · Rol: Rosa (Operaciones)
### Distribuidora Valle Verde · Manual de Procesos de Operaciones v3.2 · Vigente desde el 1 de septiembre de 2026

## 1. Mi prompt

> Actúa como asistente de operaciones de Distribuidora Valle Verde.
> Responde SOLO con lo que dice el Manual de Procesos de Operaciones v3.2.
> No uses lo que sabes de otras empresas, no supongas, no completes con sentido común.
> En cada respuesta cita la sección y la página del manual donde lo encontraste.
> Si la respuesta no está en el manual, di exactamente: "No aparece en el manual".
> No inventes plazos, cifras ni pasos. Si hay dos partes del manual que dicen algo diferente, avísame.

Lo hice así porque el problema de la otra herramienta fue que sonaba segura aunque no estaba en el manual. Si no le exijo cita y "no aparece", el asistente va a inventar.

## 2. Mis 3 preguntas y comprobación

### Pregunta 1: ¿Cuánto tiempo puede estar la mercancía recibida en el andén antes de ubicarse?

**Respuesta del asistente:** Máximo 6 horas hábiles antes de ubicarse. Si se rebasa, el supervisor lo registra como incidencia de tipo "retraso" en el formato OP-07. El producto de cámara fría no espera en el andén, se ubica de inmediato.

**Comprobación:** Sección 2.5 Tiempo en andén, página 4 del manual.
**¿Coincidía? Sí.** Al abrir el manual decía exactamente lo mismo: 6 horas hábiles, OP-07 si se rebasa, y cámara fría de inmediato. El Anexo D, página 18, también lo resume igual.

### Pregunta 2: ¿Qué hago si al contar inventario encuentro una diferencia entre lo contado y lo que dice el sistema?

**Respuesta del asistente:** Depende del tamaño:
- Menor al 1%: no se corrige en el sistema, se anota en OP-12 y se revisa al cierre trimestral.
- Del 1% al 3%: se vuelve a contar y se ajusta el sistema, lo autoriza el supervisor de turno.
- Mayor al 3%: se vuelve a contar, se ajusta y se abre una investigación en las siguientes 48 horas, lo autoriza el jefe de bodega.

**Comprobación:** Sección 8.2 Qué se hace con las diferencias, página 11 del manual.
**¿Coincidía? Sí.** Al abrir el manual la tabla decía exactamente esos tres rangos, con los mismos autorizadores y el mismo plazo de 48 horas para investigar. No le faltó ningún paso.

### Pregunta 3: ¿En cuántas horas debe reportar el cliente un producto dañado después de la entrega?

**Respuesta del asistente:** En 24 horas siguientes a la entrega, con fotografías del empaque y del producto.

**Comprobación:** Sección 6.2 Plazo para reportar daños, página 9 del manual, dice 24 horas.
**¿Coincidía? No, quedó incompleta.** Al abrir el manual encontré que la Sección 11 Control de cambios, página 14, dice que en la versión 3.2 vigente desde el 1 de septiembre el plazo se amplía de 24 a 48 horas, y que el texto de la sección 6.2 se actualizará en la siguiente edición.
Además, la Sección 1.4, página 3, dice que si una sección contradice la tabla de control de cambios, manda el control de cambios.
**Respuesta correcta según el manual vigente: 48 horas, no 24.**

## 3. Mi pregunta de control

**Pregunta que hice y que creo que NO está en el manual:** ¿Cuántos días de vacaciones le tocan a una persona de nuevo ingreso en la bodega?

**Lo que hizo el asistente:** Dijo: "No aparece en el manual".

**Qué vi al abrir el manual:** Correcto. En el Anexo A Contactos, página 15, dice que los temas de nómina, vacaciones y contratación no están cubiertos en este manual y que se consultan directamente con Recursos Humanos, extensión 2100.
En este caso el asistente sí hizo lo que le pedí: no inventó un número de días.

## 4. Mi revisión

Al contrastar con el manual encontré 2 cosas concretas:

1. **Contradicción dentro del manual:** La sección 6.2 (página 9) dice 24 horas para reportar daño, pero el control de cambios (página 14) dice 48 horas y que manda el control de cambios. El asistente solo leyó la sección 6.2 y contestó 24 horas. Decidí que para capacitar a los nuevos se usa 48 horas y que voy a avisarle al jefe de bodega, Ernesto Paz, que el texto de la 6.2 sigue sin actualizarse.

2. **Respuesta incompleta por no revisar todo el manual:** El asistente contestó bien las preguntas 1 y 2 porque estaban en una sola sección, pero en la 3 no revisó el control de cambios. Decidí que de ahora en adelante, cuando pregunte por un plazo, le voy a pedir que revise también la sección 11 y el Anexo D antes de contestar, y que yo siempre voy a verificar el plazo en el control de cambios.

Conclusión: el asistente sí puede ayudar a contestar con el manual, pero solo si le exijo cita y yo verifico en el manual, sobre todo cuando hay una actualización en el control de cambios.
