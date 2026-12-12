---
titulo: "Cobranza y mora: recuperar sin perder al cliente"
curso: "BSS: los sistemas del negocio del operador"
posicion: "Capítulo 10 de 13"
url: https://aaramirez.github.io/bss/10-cobranza.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cobranza y mora: recuperar sin perder al cliente

*La mayoría de los clientes que no pagan a tiempo se olvidaron, no se negaron. Este capítulo muestra cómo el BSS ordena la deuda por antigüedad, decide a quién avisar, cuándo suspender y cuándo dar una deuda por perdida, y cómo se mide si la cobranza recupera dinero sin espantar clientes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/10-cobranza.html.

El 16 de marzo vence la factura de marzo de Marcos Ibáñez, de la casa 37 de Las Acacias: US$45,00, el precio de su «Hogar 500», con el impuesto incluido. Marcos no paga. Tres días antes le llegó un aviso que no leyó, y al día siguiente del vencimiento, un **SMS** (*Short Message Service*, servicio de mensajes cortos), el mensaje de texto del celular. Una semana después, un WhatsApp con un enlace de pago. El 31 de marzo, día 15 de mora, su Internet baja a 1 Mbps y cualquier página que abre lo lleva a una pantalla que dice cuánto debe y cómo pagar. El 5 de abril, a las 17:40, paga en efectivo en el kiosco de la esquina, que es agente de cobro. Otras veces pagó con tarjeta en el portal o por teléfono, cuando lo llamaron del centro de contacto; esta vez se le pasó.

Ese mismo marzo, otras cinco mil cuentas de Fibra Ejemplo no pagaron a tiempo. Algunas se olvidaron, como Marcos. Otras tienen la tarjeta del débito vencida, como Carmen Díaz en julio (capítulo 9). Unas pocas no tienen con qué pagar este mes, y unas poquísimas nunca pensaron pagar. Tratarlas a todas igual es caro: o se molesta a quien solo se olvidó, o se le da tiempo de más a quien no va a pagar.

La **cobranza** (*collections*, también llamada *dunning* cuando se habla de los avisos escalonados) es el proceso que decide qué hacer con cada una. Este capítulo la abre pieza por pieza, desde cómo se ordena la deuda hasta cómo se mide.

> **Imagínalo así.** Piensa en una biblioteca de barrio con libros prestados que no vuelven. Al lector que se atrasó dos días le manda un recordatorio amable; al que lleva un mes, le bloquea el carné para nuevos préstamos, pero lo deja entrar a la sala a devolver el libro; al que lleva un año, le manda una carta formal y, al final, da el libro por perdido y lo saca del inventario. Y no trata igual al socio de veinte años que se atrasó por primera vez que al que se atrasa todos los meses.

## La antigüedad de la deuda: 30, 60 y 90 días

La primera pregunta de la cobranza no es «¿cuánto nos deben?», sino «¿desde cuándo?». Una deuda de una semana casi siempre se cobra; una de seis meses, casi nunca. Por eso el **BSS** (*Business Support Systems*, sistemas de soporte al negocio) ordena las cuentas por cobrar del capítulo 9 por **antigüedad** (*aging*): cuántos días pasaron desde que venció cada factura. El resultado es el **reporte de antigüedad de saldos** (*aging report*), que agrupa la deuda en **tramos** (*aging buckets*):

- **Corriente** (*current*): facturas emitidas que todavía no vencieron. No es mora: es lo normal.
- **1 a 30 días**: la mora temprana. La mayoría son olvidos, débitos rechazados y pagos que tardan en acreditarse.
- **31 a 60 días**: el cliente ya recibió todos los avisos y, en Fibra Ejemplo, ya está suspendido.
- **61 a 90 días**: con la política de Fibra Ejemplo, el servicio ya está cortado del todo.
- **Más de 90 días**: deuda difícil, que espera la gestión externa o el castigo.

Cada mes, la deuda de un tramo hace una de dos cosas: se paga o pasa al tramo siguiente. El porcentaje que pasa se llama **tasa de rodamiento** (*roll rate*). Si de US$200.000 vencidos en el tramo de 1 a 30 días, US$80.000 siguen impagos un mes después, la tasa de rodamiento de ese tramo es del 40 %. Es el indicador que mejor muestra si la cobranza temprana funciona: una buena estrategia baja el rodamiento del primer tramo, y todo lo que no rueda ya no envejece.

*Diagrama: **La cartera de Fibra Ejemplo por antigüedad, en un cierre de mes de ejemplo.** Cinco barras, una por tramo, con su monto en dólares: la corriente, mucho más alta que todas, y debajo los cuatro tramos de mora, cada vez más bajos. Entre cada par de tramos, una flecha con la tasa de rodamiento: 40 % de 1 a 30 hacia 31 a 60, 70 % de 31 a 60 hacia 61 a 90 y 80 % de 61 a 90 hacia más de 90. A la derecha, qué parte de cada tramo se suele recuperar: casi todo en el primero, muy poco en el último. Los números son de ejemplo.* ([ver el diagrama](https://aaramirez.github.io/bss/10-cobranza.html#10-diagrama-1))

La política base de Fibra Ejemplo pone cada acción sobre esa regla de días. El BSS decide cada paso; los que tocan el servicio los ejecutan el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación), que opera la red, y el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que le aplica a cada cliente la velocidad de su plan:

| Día desde el vencimiento | Acción | Quién la ejecuta |
|---|---|---|
| −3 | Aviso: «tu factura vence el 16» | BSS y mensajería |
| +1 | SMS: la factura venció | BSS y mensajería |
| +7 | WhatsApp con enlace de pago | BSS y mensajería |
| +10 | Campaña de llamadas preventivas, solo a la lista del día | BSS arma la lista, Contacto Uno llama |
| +15 | Suspensión parcial: 1 Mbps y portal cautivo | BSS decide, OSS y BNG ejecutan |
| +60 | Corte total | BSS decide, OSS ejecuta |
| +180 | Castigo de la deuda | Finanzas, con datos del BSS |

*Diagrama: **La escalera de cobranza de Fibra Ejemplo.** De izquierda a derecha, los días desde el vencimiento, de −3 a +180, sobre los tramos de antigüedad (corriente, 1 a 30, 31 a 60, 61 a 90 y más de 90). Arriba, cada escalón con su acción: aviso, SMS, WhatsApp, llamada preventiva (solo a la lista del día), suspensión parcial, corte total, con la devolución de la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de fibra de la casa, y castigo; el color se endurece de izquierda a derecha. Abajo, el camino de Marcos con sus fechas: vence el 16 de marzo, recibe los avisos, queda suspendido el 31 y paga el 5 de abril, día +20; la línea punteada muestra lo que le habría tocado si no pagaba: corte total el 15 de mayo y castigo el 12 de septiembre.* ([ver el diagrama](https://aaramirez.github.io/bss/10-cobranza.html#10-diagrama-2))

### Práctica (en el navegador): Arma un reporte de antigüedad y mide el rodamiento

Abre una hoja de cálculo en línea (Google Sheets o Excel para la web) o la que tengas en la computadora. Vas a usar datos inventados de dos cierres de mes.

1. En la fila 1 escribe los tramos: Corriente, 1-30, 31-60, 61-90, Más de 90.
2. En la fila 2, el cierre de marzo (en dólares): 4.300.000; 210.000; 70.000; 40.000; 90.000.
3. En la fila 3, el cierre de abril: 4.320.000; 205.000; 84.000; 49.000; 118.000.
4. Calcula la morosidad de cada mes: lo vencido (los cuatro tramos de mora) dividido entre el total. Para marzo: `=SUMA(B2:E2)/SUMA(A2:E2)`.
5. Calcula el rodamiento de cada tramo: lo que hay en abril en un tramo dividido entre lo que había en marzo en el tramo anterior. Para 1-30 → 31-60: `=C3/B2`. Repite para 31-60 → 61-90 y para 61-90 → más de 90 (este último es aproximado: «más de 90» acumula meses anteriores).

**Qué observar:** la morosidad total cambia poco de un mes al otro (de 8,7 % a 9,5 %), pero el rodamiento cuenta otra historia: el 40 % de lo que estaba en 1-30 pasó a 31-60, y el 70 % de lo que estaba en 31-60 siguió rodando. Cuanto más viejo el tramo, más alto el rodamiento: la deuda vieja casi no se cobra. Por eso la cobranza pone el esfuerzo en los primeros 30 días. Los números son inventados; en un operador real cambian por país, segmento y época del año.

## Estrategias por segmento y por riesgo

No todos los morosos son iguales, y tratarlos igual cuesta dinero en las dos direcciones. Los equipos de cobranza suelen distinguir, a grandes rasgos, tres grupos:

- **Los que se olvidaron o tuvieron un tropiezo técnico**: una tarjeta vencida, un débito rechazado, un viaje. Son la mayoría de la mora temprana, pagan con un recordatorio y se molestan si se los trata como deudores.
- **Los que no pueden pagar ahora**: un mes difícil. Quieren pagar, pero más tarde o en partes. Una promesa o un acuerdo de pago los recupera; un corte temprano los empuja a irse.
- **Los que no tienen intención de pagar**: incluido el fraude de suscripción, que contrata con datos falsos (lo trata el capítulo 11). Con ellos, cada día de espera es deuda nueva.

Para saber en qué grupo está cada cuenta, el BSS combina dos ejes:

- **El riesgo**: qué tan probable es que esa cuenta no pague. Se estima con el historial de pagos (¿se atrasó antes?, ¿cuánto tardó?), la antigüedad como cliente, el medio de pago, la evaluación de crédito que se hizo al vender (capítulo 3) y, cada vez más, un modelo estadístico (más abajo).
- **El valor**: cuánto pierde el operador si la cuenta se va. Un cliente de «Hogar 1000» con IP fija y diez años de antigüedad vale más que uno de dos meses, y una empresa con cien sucursales, mucho más que un hogar.

Con esos dos ejes se arma una **estrategia de cobranza** (*collection strategy*) distinta por segmento: qué avisos, por qué canal, cuándo suspender y si se ofrece un acuerdo. Las reglas viven en el **motor de cobranza** (*collections engine* o *dunning engine*), la pieza del BSS que cada día recorre las cuentas vencidas, mira en qué paso está cada una y decide el siguiente. En el mapa de procesos de TM Forum, la asociación de la industria, que se llama **eTOM** (*enhanced Telecom Operations Map*, mapa mejorado de operaciones de telecomunicaciones), este trabajo es el proceso *Manage Customer Debt Collection*, dentro de las cuentas por cobrar del cliente; los datos con que trabaja vienen de las **API** (*Application Programming Interfaces*, interfaces de programación) del capítulo 9: la cuenta (**TMF666**, *Account Management*) y sus facturas con su saldo pendiente (**TMF678**, *Customer Bill Management*).

*Diagrama: **Cuatro segmentos, cuatro tratos.** Una matriz con el riesgo de no pago en el eje horizontal y el valor del cliente en el vertical. Arriba a la izquierda, valor alto y riesgo bajo: recordatorio amable, sin suspensión temprana y llamada personal si se atrasa. Arriba a la derecha, valor alto y riesgo alto: llamada temprana y acuerdo de pago antes de suspender. Abajo a la izquierda, valor bajo y riesgo bajo: la política base automática, la de Marcos. Abajo a la derecha, valor bajo y riesgo alto: avisos más tempranos, suspensión más pronta y revisión de fraude. En cada cuadrante, un ejemplo de quién cae ahí.* ([ver el diagrama](https://aaramirez.github.io/bss/10-cobranza.html#10-diagrama-3))

Una buena estrategia se prueba antes de aplicarla a todos. Los equipos de cobranza usan la técnica de **campeón y retador** (*champion/challenger*): la estrategia vigente, el campeón, se aplica a la mayoría de las cuentas, y una variante, el retador, a una muestra elegida al azar, por ejemplo el 10 %. Si después de unos meses el retador recupera más, con menos llamadas y menos bajas, se convierte en el nuevo campeón. Es la misma idea de un experimento con grupo de control, aplicada a cobrar.

## Avisos antes de suspender: SMS, WhatsApp, correo y notificación en la app

El aviso más barato es el que llega antes del vencimiento. El de Fibra Ejemplo sale tres días antes: «Tu factura de US$45,00 vence el 16. Págala en un toque: [enlace]». Para el que tiene débito automático, el mismo aviso dice «el 16 se debitará de tu tarjeta terminada en 4417», y eso le da tiempo de cambiar una tarjeta vencida antes del rechazo.

Cada canal tiene su papel:

- **SMS**. Llega a cualquier celular, aun sin datos. Es corto y caro por mensaje, y los enlaces despiertan desconfianza por las estafas. Un detalle técnico que cuesta dinero: un SMS normal admite 160 caracteres con el alfabeto básico de la telefonía móvil, el **GSM-7**; si el texto lleva un carácter que ese alfabeto no tiene, el mensaje entero pasa a otra codificación, **UCS-2**, que admite solo 70 caracteres por mensaje, y el aviso se parte en dos o tres, que se cobran por separado.
- **WhatsApp**. Se lee mucho más y permite pagar desde la conversación. Las empresas lo usan a través de la **API de WhatsApp Business**, y los mensajes que inicia la empresa deben usar **plantillas** (*message templates*) aprobadas antes por Meta, con categorías como «utilidad» para avisos de cuenta. Además, requiere el consentimiento del cliente, que el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) debe tener registrado (capítulo 3).
- **Llamada**. La más cara. Cada madrugada el BSS arma la lista de la campaña de llamadas preventivas y se la pasa a **Contacto Uno**, el centro de contacto tercerizado, donde un agente o un mensaje de voz automático llaman antes de la suspensión. El cliente puede pagar en la misma llamada.
- **Correo**. Puede llevar la factura completa y el detalle, pero se pierde entre promociones.
- **Notificación en la app**. Lleva directo al botón de pago, pero solo llega a quien instaló la app y aceptó las notificaciones.
- **Aviso en el navegador**. Exclusivo de un operador de Internet: el BNG puede mostrar una página de aviso una vez y después dejar navegar. Cómo lo hace está en el curso [BNG](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html).

Para el BSS, cada aviso es una tarea que el motor de cobranza le encarga a un servicio de mensajería. TM Forum tiene una API para eso, la **TMF681** (*Communication*, comunicaciones), que manda un mensaje a un cliente por un canal. Dos reglas técnicas evitan los peores errores:

- **Cancelar al pagar.** El aviso del día +7 se programa el día +1, pero antes de salir el sistema vuelve a mirar la cuenta. Si el pago llegó en el medio, el aviso no sale. Un «tu factura sigue impaga» a quien pagó ayer genera una llamada y mucha desconfianza.
- **Horarios y frecuencia.** Nada de mensajes de madrugada, ni tres por día. Muchas leyes de protección al consumidor fijan horarios y frecuencias máximas para la cobranza; esas reglas deben estar escritas en el motor, no en la memoria de alguien.

Un buen aviso dice **cuánto**, **hasta cuándo** y **cómo pagar en un toque**, sale de un remitente que el cliente reconoce y nunca pide claves ni datos de la tarjeta.

### Práctica (en el navegador): Cuánto cuesta un acento en un SMS

Vas a usar una calculadora pública de segmentos de SMS, gratuita y sin registro: [Message Segment Calculator](https://twiliodeved.github.io/message-segment-calculator/), publicada por Twilio, un proveedor de mensajería.

1. Escribe este aviso: `Fibra Ejemplo: tu factura de US$45,00 vencio el 16. Paga aqui para evitar la suspension: ejemplo.com/pagar`. Mira la codificación (*Encoding*) y la cantidad de segmentos.
2. Ahora escríbelo con los acentos correctos: `venció`, `aquí`, `suspensión`. Mira otra vez.
3. Prueba con la ñ (`año`) y con la é (`café`), que sí están en el alfabeto básico, y compara con la á o la ó.
4. Acorta el texto con acentos hasta que vuelva a caber en un solo segmento.

**Qué observar:** sin acentos, el aviso usa GSM-7 y cabe en un segmento de 160 caracteres. Con una sola ó, pasa a UCS-2 y se parte en dos segmentos de hasta 67 caracteres cada uno (los 70 de un mensaje suelto se reducen cuando hay que unir varios), y se cobran los dos. Multiplicado por miles de avisos al mes, un acento cuesta dinero. La decisión no es solo técnica: un aviso sin acentos ahorra, pero puede parecer descuidado o una estafa. Por eso las plantillas de aviso se diseñan y se prueban, no se escriben al pasar.

## Suspender: el BSS decide, la red ejecuta

El día +15, si Marcos no pagó, el motor de cobranza decide suspenderlo. «Decide» es la palabra exacta: la suspensión es una decisión del negocio que toma el BSS, y la red solo la ejecuta. El BSS no sabe nada del BNG ni de RADIUS; sabe que la cuenta `CF-48037` cumple las condiciones para suspender, y manda una orden.

Antes de mandarla, el motor revisa una lista de controles. Cada uno existe porque alguna vez faltó:

1. **¿Terminó la conciliación del día?** Si el archivo de los agentes todavía no se procesó, el pago de Marcos puede estar en camino (capítulo 9). El lote de suspensiones corre después de conciliar, nunca antes. En el curso Automatizar el BNG, un lote de cobranza corta por error a Raquel Montes (casa 143) a las 8:02 de un lunes: había pagado a las 7:40.
2. **¿Hay un reclamo abierto por ese monto?** Muchas reglas impiden suspender por una deuda que el cliente está disputando.
3. **¿Hay una promesa de pago vigente?** Si Marcos prometió pagar el viernes, no se lo suspende el jueves.
4. **¿La deuda supera el mínimo?** Suspender por US$0,40 de diferencia de redondeo genera una llamada que cuesta más que la deuda.
5. **¿Es un día y una hora permitidos?** Algunos países prohíben suspender en fines de semana, feriados o vísperas, para que el cliente tenga dónde pagar.
6. **¿Es un servicio protegido?** Una línea con acceso a emergencias, un cliente de salud, un organismo público: casos con reglas propias.

Si todo da «sí», el BSS genera una **orden de suspensión** (*suspension order*) y se la manda al OSS. Ahí la recibe el **servicio de órdenes**, el único sistema de Fibra Ejemplo que manda cambios a las sesiones: pone la cuenta con el perfil de suspensión en el **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios), el servidor que autoriza cada sesión, y le manda al BNG un **CoA** (*Change of Authorization*, cambio de autorización), un mensaje del protocolo RADIUS que cambia la sesión abierta sin cortarla. El RADIUS no decide nada: guarda el perfil que le indican. Desde ese momento, Marcos navega a 1 Mbps y cualquier página lo lleva al **portal cautivo** (*captive portal*), la página que solo deja pagar. Su ONT sigue encendida y el operador la sigue viendo. Cómo funciona esto por dentro, y por qué conviene mucho más que cortar la fibra, está en el capítulo 44 de «Cómo funciona un telco», [«Corte y reconexión»](https://aaramirez.github.io/telco/44-corte-y-reconexion.html), y en el capítulo [«Cambiar en caliente»](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html) del curso BNG. El proceso técnico de la orden es del curso [OSS](https://aaramirez.github.io/oss/temario.html).

Lo que sí es del BSS es cerrar el círculo: la suspensión no está hecha cuando sale la orden, sino cuando el OSS confirma que la red la aplicó. Una orden que el BNG rechazó y nadie miró es un cliente que «está suspendido» en el sistema y sigue navegando a 500 Mbps sin pagar.

Si Marcos no hubiera pagado, el día +60 el motor habría dado el paso siguiente: el **corte total** (*full disconnection*), sin portal ni navegación, y el inicio de la baja del servicio, con el pedido de devolución de la ONT, que está en **comodato** (*loan for use*, préstamo de uso): si no la devuelve, se le cobran US$60.

*Diagrama: **La suspensión de Marcos, del BSS a la red.** Cinco participantes: el motor de cobranza, la mensajería, el servicio de órdenes del OSS, el BNG y la casa 37; el tiempo corre hacia abajo. ① El 31 de marzo a las 8:00, después de la conciliación, el motor revisa la cuenta `CF-48037`: 15 días de mora por US$45,00, sin reclamo, sin promesa, deuda mayor que el mínimo y día hábil. ② Manda la orden de suspensión al OSS. ③ El servicio de órdenes manda el CoA con el perfil de suspensión al BNG y ④ el BNG contesta ACK (*acknowledgement*, acuse de recibo). ⑤ El servicio de órdenes confirma la orden cumplida al BSS. ⑥ La mensajería le avisa a Marcos por SMS que su servicio quedó limitado y cómo pagar. ⑦ Cuando Marcos abre una página, el BNG lo lleva al portal de pago. A la derecha, las fases: decidir (BSS), ejecutar (OSS y red) y avisar.* ([ver el diagrama](https://aaramirez.github.io/bss/10-cobranza.html#10-diagrama-4))

Diseña tu propia política y mira qué pasa con la recuperación, las llamadas y las bajas.

> **Laboratorio interactivo: Diseña la cobranza**
>
> Elige cuántos días esperar antes de suspender, qué avisos mandar, cómo suspender y si se trata distinto a cada segmento. Mira cuánto se recupera en 30 días, cuántas llamadas recibe atención por cada 100 suspensiones, cuántos suspendidos se dan de baja y cuánto cuestan los avisos. Empieza con la política base de Fibra Ejemplo y cambia una cosa por vez.
>
> Modelo didáctico con 1.000 facturas que, tres días antes de vencer, todavía no se pagaron. Muestra tendencias, no datos de un operador real.
>
> Se usa en la página: https://aaramirez.github.io/bss/10-cobranza.html#10-lab-1

## Promesas y acuerdos de pago

No todos los que no pagan hoy pueden pagar hoy. Supón que el día +15, en lugar de pagar, Marcos entra al portal y aprieta «Pagaré el viernes». Es una **promesa de pago** (*promise to pay*): un compromiso con fecha que el BSS registra en la cuenta. A cambio, el sistema puede darle una **reconexión de confianza** (*trust reconnection*): le devuelve el servicio por unos días, sin haber pagado todavía.

Bien diseñada, la promesa es **autoservicio** (*self-service*), con reglas simples que el motor aplica solo:

- Una promesa por ciclo, con un plazo máximo corto (por ejemplo, cinco días).
- Solo para cuentas sin promesas incumplidas recientes.
- El motor vigila la fecha: si el pago llega, cierra la promesa como cumplida; si no, vuelve a suspender automáticamente y no ofrece otra promesa por un tiempo.

Mal diseñada, la promesa se vuelve un hábito: el cliente aprende que siempre puede patear la deuda unos días más. Por eso el indicador clave es el **porcentaje de promesas cumplidas** (*promise kept rate*), por segmento.

El **acuerdo de pago** (*payment arrangement* o *installment plan*) es la versión grande: una deuda de varios meses se divide en cuotas, que se suman a las facturas siguientes. Lo negocia una persona de cobranza o un canal digital con reglas, y para el BSS es un objeto propio con su calendario: cada cuota tiene su vencimiento, y si se incumple una, el acuerdo se cae y la deuda vuelve completa a la escalera de cobranza. Mientras el acuerdo está vigente, el motor no suspende por esa deuda.

*Diagrama: **La promesa de pago, estado por estado.** Una cuenta suspendida (a la izquierda) pasa a «promesa vigente» cuando el cliente promete pagar, y recibe una reconexión de confianza. Desde ahí hay dos salidas. Si el pago llega antes de la fecha, la promesa se cumple y la cuenta vuelve a «al día». Si la fecha pasa sin pago, la promesa se incumple, la cuenta vuelve a «suspendida» de manera automática y queda marcada: no puede prometer de nuevo durante 90 días. Abajo, quién mueve cada flecha: el cliente, el motor de cobranza o el reloj.* ([ver el diagrama](https://aaramirez.github.io/bss/10-cobranza.html#10-diagrama-5))

## Castigo de cartera y agencias externas

Cuando la deuda envejece sin respuesta, la cobranza cambia de herramientas. En Fibra Ejemplo, después del corte total del día +60 viene la **baja del servicio** (*service termination*): se cierra el contrato, el OSS libera el puerto (curso OSS) y se pide la devolución de la ONT. La deuda, en cambio, sigue viva, y con ella se puede hacer tres cosas:

- **Gestionarla por dentro**, con llamadas y cartas.
- **Entregarla a una agencia de cobranza externa** (*collection agency*), que cobra una **comisión** sobre lo que recupera. Al operador le conviene para la deuda vieja y de montos chicos, que no justifica el tiempo de su propio equipo. El BSS le manda a la agencia un archivo con las cuentas asignadas y recibe de vuelta los pagos y las gestiones; esos pagos siguen el mismo camino de conciliación del capítulo 9.
- **Venderla** a una empresa que compra carteras vencidas por una fracción de su valor. Es menos común en deuda de clientes residenciales y depende mucho de la regulación del país.

A los 180 días, Fibra Ejemplo hace el **castigo de cartera** (*write-off*): reconoce en la contabilidad que esa deuda probablemente no se va a cobrar y la saca de las cuentas por cobrar. Castigar no es perdonar: el cliente sigue debiendo, y si paga años después, el pago entra como un ingreso recuperado. Lo que cambia es la contabilidad. Para que el golpe no llegue de sorpresa, finanzas va apartando cada mes una **provisión** (*allowance for doubtful accounts*), una estimación de cuánto de la cartera vencida no se va a cobrar, calculada con las tasas de rodamiento de la primera sección.

Muchos operadores, además, informan la deuda a una **central de riesgo** (*credit bureau*), la empresa que guarda el historial de crédito de las personas, siempre según lo que permita la ley de cada país y con los avisos previos que exija. Esa misma central es la que se consulta al vender (capítulo 3), y así se cierra el círculo: la deuda de hoy es el riesgo de la próxima venta.

## Los modelos que predicen el no pago: cómo se usan sus resultados

Las reglas por segmento de la segunda sección se pueden afinar con un **modelo de riesgo de cobranza** (*collection score* o *propensity-to-pay model*): un modelo estadístico que, antes de que la factura venza o en los primeros días de mora, estima la probabilidad de que cada cuenta pague sola, pague con ayuda o no pague. Cómo se construye y se valida un modelo así es tema de los cursos de Datos e IA, como [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/) y [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/). Aquí importa cómo lo usa el BSS.

El modelo no decide nada por sí mismo: entrega un número por cuenta, por ejemplo de 0 a 1000, y el motor de cobranza lo usa como un dato más en sus reglas:

- **Para elegir el trato.** Una cuenta con alta probabilidad de pagar sola recibe solo el recordatorio; una con baja probabilidad recibe una llamada antes del vencimiento o una oferta de acuerdo.
- **Para elegir el orden.** El equipo que llama empieza por las cuentas donde una llamada cambia más el resultado, no por las de mayor deuda.
- **Para elegir el momento.** Un cliente que siempre paga el día 14 no necesita el aviso del día −3; uno que se atrasó dos veces, sí.

Tres cuidados acompañan siempre su uso:

- **Que se pueda explicar.** Si el modelo hace que a un cliente se lo suspenda antes, el operador debe poder decir por qué, con datos que el cliente reconozca.
- **Que respete los datos personales.** Usar solo los datos que el cliente autorizó y que la ley permite; el curso [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/) trata las reglas.
- **Que se mida contra un grupo de control.** La técnica de campeón y retador de la segunda sección: si el modelo no recupera más que las reglas simples, no vale lo que cuesta.

> **Un caso real.** Un operador FTTH de la región mandaba los mismos avisos, con el mismo tono, a toda su mora, y llamaba por teléfono a todas las cuentas que llegaban al día +10. El centro de llamadas no daba abasto, y la mitad de las llamadas eran a clientes que habrían pagado solos esa misma semana. Probó un retador en una muestra: separó las cuentas por historial de pago, mandó solo recordatorios con enlace de pago a las de buen historial y concentró las llamadas en las de riesgo alto, antes del vencimiento. Después de tres ciclos, la muestra había recuperado lo mismo con muchas menos llamadas, y los clientes de buen historial reclamaban menos por el tono de los avisos. El retador pasó a ser la política de todos. La lección: cobrar mejor no es cobrar más fuerte, es cobrar con el trato adecuado para cada cliente.

## Indicadores: morosidad, recuperación, llamadas por corte y bajas después de un corte

La cobranza se mide con pocos números, pero mirados juntos. Los **indicadores** (*KPI*, *Key Performance Indicators*, indicadores clave de desempeño) más usados son:

| Indicador | Qué mide | Qué conviene |
|---|---|---|
| **Morosidad** (*delinquency rate*) | Lo vencido sobre el total de la cartera, por tramo | Que baje, sobre todo en los tramos largos |
| **Rodamiento** (*roll rate*) | Qué parte de cada tramo pasa al siguiente en un mes | Que baje en el primer tramo |
| **Recuperación** (*recovery* o *cure rate*) | Qué parte de la mora se paga, y en cuántos días | Que suba y que sea rápida |
| **Días de cobro** (*DSO*, *Days Sales Outstanding*) | Cuántos días tarda en promedio en cobrarse lo facturado | Que bajen |
| **Llamadas por cada 100 suspensiones** | Cuánto trabajo le da cada suspensión a atención | Que bajen: avisos claros y portal útil |
| **Bajas después de un corte** (*churn*) | Qué parte de los suspendidos se va del operador | Que bajen: es el costo oculto de cortar mal |
| **Promesas cumplidas** | Qué parte de las promesas de pago se cumple | Que suba, por segmento |
| **Cortes equivocados** | Clientes suspendidos que ya habían pagado | Cero |

Una cuenta simple para los **días de cobro** es: cuentas por cobrar al cierre del mes, divididas entre lo facturado en el mes, por 30. Con US$4.300.000 facturados y US$4.788.000 por cobrar (la cartera de la primera figura: lo corriente, que todavía no vence, más la mora), el DSO es de unos 33 días: en promedio, Fibra Ejemplo tarda 33 días en convertir una factura en dinero. Como sus facturas vencen a los 15 días de emitidas, todo lo que pase de 15 es efecto de la mora y del tiempo de los canales.

Los indicadores se contradicen a propósito, y por eso se miran juntos. Si la morosidad baja pero las bajas después del corte suben, se está cobrando a costa de perder clientes. Y si los cortes equivocados no son cero, ningún otro número importa: hay clientes que pagaron y están cortados.

Mira cómo una política cambia la forma de la cartera.

> **Laboratorio interactivo: Cartera por antigüedad**
>
> Mueve el porcentaje de facturas que no se pagan al vencer y cambia la política: avisos, día de la suspensión parcial y día del corte total. Mira cómo se reparte la deuda entre los tramos de 1 a 30, 31 a 60, 61 a 90 y más de 90 días, las tasas de rodamiento entre tramos, la morosidad y cuánto se castiga cada mes.
>
> Fibra Ejemplo factura unos US$4.300.000 por mes. Tasas de rodamiento de un modelo didáctico; la línea punteada de cada barra es la política base (5 %, SMS y WhatsApp, suspensión +15, corte +60).
>
> Se usa en la página: https://aaramirez.github.io/bss/10-cobranza.html#10-lab-2

> **En la práctica.** Si trabajas en atención, la escalera de cobranza explica muchas llamadas: el cliente que dice «me cortaron sin avisar» casi siempre recibió tres avisos por canales que no mira, y saber cuáles fueron y cuándo salieron cambia la conversación. Si trabajas en finanzas, el rodamiento y la provisión te dicen cuánto de lo facturado se va a cobrar de verdad. Si trabajas en mercadeo, cada baja después de un corte es un cliente que costó adquirir. Y si trabajas en sistemas, tu trabajo es que el motor nunca suspenda a quien pagó: conciliar antes de suspender y confirmar cada orden con la red.

La idea con la que cierra este capítulo es la que guía toda la cobranza: **cobrar bien es cobrar temprano y con el canal correcto; cortar es la última herramienta, no la primera.**

### Pruébate

- **¿Qué es la tasa de rodamiento y por qué importa más en el primer tramo?**
  Respuesta: Es la parte de la deuda de un tramo que pasa al siguiente en un mes sin pagarse. Importa más en el primer tramo porque la deuda que no rueda ya no envejece, y la deuda vieja casi no se cobra.
- **Nombra los dos ejes con que se segmenta la mora y un trato para cada combinación extrema.**
  Respuesta: Riesgo de no pago y valor del cliente. Valor alto y riesgo bajo: recordatorio amable y llamada personal, sin suspensión temprana. Valor bajo y riesgo alto: avisos tempranos, suspensión pronta y revisión de fraude.
- **¿Por qué el aviso del día +7 se revisa justo antes de salir, aunque se haya programado el día +1?**
  Respuesta: Porque el pago puede haber llegado en el medio; avisar «tu factura sigue impaga» a quien ya pagó genera llamadas y desconfianza.
- **¿Qué controles revisa el motor antes de mandar una suspensión?**
  Respuesta: Que terminó la conciliación del día, que no hay un reclamo abierto ni una promesa vigente, que la deuda supera el mínimo, que es un día y una hora permitidos y que el servicio no está protegido.
- **¿En qué se diferencia el castigo de cartera de perdonar la deuda?**
  Respuesta: El castigo es contable: la deuda sale de las cuentas por cobrar porque probablemente no se cobrará, pero el cliente sigue debiendo y, si paga, el pago entra como ingreso recuperado.
- **Con US$4.300.000 facturados en el mes y US$4.788.000 por cobrar al cierre, ¿cuál es el DSO aproximado?**
  Respuesta: 4.788.000 ÷ 4.300.000 × 30 ≈ 33 días.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué limita la ley de protección al consumidor de tu país en la cobranza: horarios, frecuencia de mensajes, llamadas a terceros o informes a centrales de riesgo?
   Pista: busca en el sitio de la autoridad de protección al consumidor o del regulador de telecomunicaciones.
2. ¿Qué es la curva ROC y cómo se usa para comparar dos modelos que predicen el no pago?
   Pista: busca «curva ROC AUC modelo de riesgo de crédito».
3. ¿Cómo se calcula la provisión para cuentas incobrables con el método de las tasas de rodamiento o con la matriz de pérdidas esperadas?
   Pista: busca «NIIF 9 pérdidas crediticias esperadas matriz de provisiones».
4. ¿Por qué las plantillas de WhatsApp Business se dividen en categorías como utilidad, autenticación y marketing, y qué cambia en su precio?
   Pista: busca las guías de plantillas de mensajes de WhatsApp Business.
5. ¿Qué es un experimento A/B y qué tamaño de muestra hace falta para que la diferencia entre el campeón y el retador no sea casualidad?
   Pista: busca «tamaño de muestra prueba A/B proporciones».

### Para saber más

- [Corte y reconexión, capítulo 44 de Cómo funciona un telco](https://aaramirez.github.io/telco/44-corte-y-reconexion.html) · lectura
- [Cambiar en caliente: el CoA y el portal de pago, del curso BNG](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html) · curso
- [Dunning (process) (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Dunning_(process)) · lectura
- [Write-off (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Write-off) · lectura
- [Days sales outstanding (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Days_sales_outstanding) · lectura
- [GSM 03.38, el alfabeto de los SMS (Wikipedia, inglés)](https://en.wikipedia.org/wiki/GSM_03.38) · lectura
