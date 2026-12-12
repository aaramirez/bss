---
titulo: "Pagos y conciliación: que cada pago llegue a su cliente"
curso: "BSS: los sistemas del negocio del operador"
posicion: "Capítulo 09 de 13"
url: https://aaramirez.github.io/bss/09-pagos-y-conciliacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pagos y conciliación: que cada pago llegue a su cliente

*Cobrar no termina cuando el cliente paga: hay que saber quién pagó, aplicarlo a la factura correcta, cuadrarlo con el banco y, si estaba suspendido, devolverle el servicio. Este capítulo sigue el dinero desde el agente de la esquina hasta el sistema contable.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/09-pagos-y-conciliacion.html.

Son las 20:15 del 1 de agosto. Carmen Díaz abre la app de Fibra Ejemplo en el sillón de su casa, en Las Acacias, para resolver lo que le avisó un WhatsApp el 30 de julio: su factura de julio, de US$54,00, venció el 23 y sigue impaga. No es que se haya olvidado. Tiene débito automático, pero la tarjeta asociada venció en junio y el banco rechazó el cobro. Carmen carga la tarjeta nueva, aprieta «Pagar» y en dos segundos la app dice «Pago recibido. Tu cuenta está al día».

Para Carmen, el asunto terminó. Para Fibra Ejemplo, ese «pago recibido» abre una cadena de trabajo que sigue hasta el día siguiente: registrar el pago, aplicarlo a la factura correcta, apagar los avisos de cobranza que estaban por salir, esperar a que la pasarela le liquide el dinero, cuadrar el extracto del banco contra lo registrado y pasarle el resumen al sistema contable. Cien mil clientes pagan por siete u ocho caminos distintos, y cada camino trae el dinero con otra velocidad, otro costo y otra forma de decir quién pagó.

Este capítulo recorre esa cadena. Al final, vuelve un vecino de Carmen, Marcos Ibáñez, que pagó en efectivo en un agente y quiere saber por qué sigue sin Internet.

*Diagrama: **El camino del dinero.** Arriba, los canales por donde paga el cliente: el agente de cobro de la esquina, la banca en línea, la pasarela de la web y la app, el débito automático y las billeteras. En el centro, en color tierra, las tres tareas del BSS con cada pago: registrarlo, aplicarlo a una factura y conciliarlo con el banco. A la derecha, el extracto del banco entra a la conciliación. Abajo, lo que el pago dispara: la cobranza deja de perseguir al cliente; el **OSS** (*Operations Support Systems*, los sistemas que operan la red) lo reconecta si estaba suspendido, con un **CoA** (*Change of Authorization*, cambio de autorización) al **BNG** (*Broadband Network Gateway*, el equipo que controla la navegación de cada cliente), y el sistema contable, el **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales), recibe el resumen del día. Este capítulo vive en la franja de color tierra; la pasarela y el ERP tienen sus propios cursos.* ([ver el diagrama](https://aaramirez.github.io/bss/09-pagos-y-conciliacion.html#09-diagrama-1))

## Medios de pago: efectivo en agentes, transferencias, tarjetas, débito automático y billeteras

> **Imagínalo así.** Piensa en el tesorero de un club de barrio. Los socios le pagan la cuota de mil maneras: algunos le dan billetes en la cancha, otros le transfieren, otros dejan el dinero en el kiosco de la esquina para que se lo pase el fin de semana, y unos pocos tienen la cuota descontada del sueldo. El tesorero tiene que anotar cada pago en la ficha del socio correcto, aunque el del kiosco le llegue tres días tarde y con un papelito ilegible, y a fin de mes cuadrar su cuaderno con lo que de verdad hay en la cuenta del club.

Un operador de fibra tiene el mismo problema, multiplicado. Estos son los **medios de pago** (*payment methods*) más comunes en la región, cada uno con su forma de avisar:

- **Efectivo en agentes de cobro.** Farmacias, kioscos, supermercados o redes de cobranza que reciben el pago en caja. En inglés se habla de *cash collection agents* o *payment agents*. Es el medio de quien no usa banco, y en muchos barrios es el principal. El agente avisa de dos maneras: en línea, consultando y confirmando cada pago contra el sistema del operador, o con un **archivo de rendición** que manda una vez al día con todos los pagos que recibió.
- **Banca en línea y transferencias.** El cliente paga desde la app de su banco, en la sección de «pago de servicios», o hace una **transferencia** (*bank transfer*) a la cuenta del operador. Con «pago de servicios» el banco tiene un convenio con el operador y conoce sus deudas; con una transferencia común, el operador recibe dinero con la referencia que el cliente haya escrito, si escribió alguna.
- **Tarjeta de crédito o débito.** En la web, en la app o en el portal de pago, a través de una **pasarela de pago** (*payment gateway*), el servicio que habla con las redes de tarjetas y con los bancos. La respuesta llega en segundos, pero el dinero llega uno o varios días después, descontada la comisión.
- **Débito automático** (*direct debit* o *recurring payment*). El cliente autoriza una vez y el operador cobra cada mes sin que nadie haga nada: contra una cuenta bancaria o contra una tarjeta guardada. Es el medio que menos mora genera, hasta que la tarjeta vence, como le pasó a Carmen.
- **Billeteras digitales** (*digital wallets*) y pagos con código **QR** (*Quick Response*, el cuadrado que se lee con la cámara). Aplicaciones de pago del celular, cada vez más usadas para pagos chicos. Para el BSS se parecen a una tarjeta: confirmación inmediata y liquidación posterior.

Cada medio difiere en cuatro cosas que el BSS tiene que manejar:

| Medio | Confirmación | El dinero llega | Quién dice qué cliente pagó |
|---|---|---|---|
| Agente en línea | Segundos | Al día siguiente o en la semana, según el contrato con la red de cobro | El sistema del operador, que el agente consultó |
| Agente por archivo | Al día siguiente | Al día siguiente o después | El archivo de rendición |
| Pago de servicios del banco | Segundos u horas | Al día siguiente | El banco, con el número de cliente |
| Transferencia común | Cuando aparece en el extracto | En horas | La referencia escrita por el cliente, si la hay |
| Tarjeta o billetera | Segundos | Días después, sin la comisión | La pasarela, con el número de cuenta |
| Débito automático | Al procesar el lote | Al día siguiente | El propio operador, que inició el cobro |

La columna de la derecha es la que más importa en este capítulo. Un pago del que no se sabe quién lo hizo es dinero en el banco y deuda en la ficha del cliente al mismo tiempo.

*Diagrama: **El débito rechazado de Carmen y su pago por la app.** Cinco participantes: Carmen, la mensajería del operador, el BSS (facturación, pagos y cobranza), la pasarela y el banco emisor de la tarjeta; el tiempo corre hacia abajo. ① El 20 de julio sale el aviso «el 23 se debitarán US$54,00». ② El 23 el BSS manda el cobro del débito a la pasarela, ③ la pasarela lo pasa al banco y ④ vuelve rechazado: tarjeta vencida. ⑤ La factura sigue abierta y la cobranza manda el **SMS** (*Short Message Service*, mensaje de texto) del día +1 (24 de julio) y ⑥ el WhatsApp del día +7 (30 de julio). ⑦ El 1 de agosto Carmen paga por la app con la tarjeta nueva, ⑧ la pasarela la autoriza y ⑨ avisa al BSS, que aplica el pago, deja la factura saldada y cancela los avisos pendientes. A la izquierda, la fecha y los días desde el vencimiento. La suspensión, prevista para el día +15, nunca llega.* ([ver el diagrama](https://aaramirez.github.io/bss/09-pagos-y-conciliacion.html#09-diagrama-2))

## Las pasarelas a fondo están en «Pasarelas de pago»; aquí, lo que el BSS hace con el pago

Cómo una pasarela autoriza una tarjeta, qué es la **tokenización** (*tokenization*, cambiar el número de la tarjeta por un código que no sirve fuera de ese comercio) o cómo se protege un pago en línea es tema del curso [Pasarelas de pago](https://aaramirez.github.io/pasarelas-de-pago/). Para el BSS, la pasarela es una caja negra que en algún momento dice «la cuenta `CF-48214` pagó US$54,00 con tarjeta, autorización número tal». Lo que pasa después es trabajo del BSS, y son tres tareas:

1. **Registrar el pago.** Crear un registro con quién pagó (la cuenta de facturación), cuánto, cuándo, por qué canal, con qué medio y con qué identificador de la operación en el canal. Ese registro es la prueba de que el dinero existe, aunque todavía no haya llegado al banco.
2. **Aplicarlo.** Decidir a qué factura o facturas va ese dinero, y qué hacer con lo que sobre o falte. Es la sección siguiente.
3. **Avisar a los demás.** Publicar un **evento** (*event*), un mensaje del tipo «se registró un pago en la cuenta tal», para que la cobranza deje de perseguir al cliente, el OSS lo reconecte si hace falta y el **CRM** (*Customer Relationship Management*, el sistema de gestión de clientes) muestre la cuenta al día.

TM Forum, la asociación de la industria que publica los marcos del capítulo 2, tiene una **Open API** (interfaz abierta de la industria) para cada pieza de este trabajo. La **TMF676** (*Payment Management*, gestión de pagos) define el recurso `payment`: un pago con su cuenta (`account`), su medio (`paymentMethod`), su monto total (`totalAmount`), su canal (`channel`), las facturas a las que se aplica (`paymentItem`) y un identificador del canal (`correlatorId`); también define las devoluciones (`refund`) y eventos como `paymentCreateEvent`. La **TMF670** (*Payment Methods*, medios de pago) guarda los medios registrados de cada cliente, como la tarjeta del débito de Carmen. La **TMF678** (*Customer Bill Management*, gestión de facturas del cliente) muestra cada factura con su monto adeudado (`amountDue`), su saldo pendiente (`remainingAmount`), los pagos aplicados (`appliedPayment`) y un estado que pasa, entre otros, por `sent` (enviada), `partiallyPaid` (pagada en parte) y `settled` (saldada). Y la **TMF666** (*Account Management*, gestión de cuentas) maneja la cuenta de facturación, como la `CF-48214` de Carmen.

En el mapa de procesos de TM Forum, **eTOM** (*enhanced Telecom Operations Map*), todo esto vive en el proceso de cuentas por cobrar del cliente: una parte recibe los pagos y los concilia con las facturas, y otra cobra lo vencido, que es el capítulo siguiente.

### Práctica (en la terminal): Mira qué campos tiene un pago según TM Forum

Vas a descargar la definición pública de la API TMF676 desde el repositorio de TM Forum en GitHub y listar los campos de un pago. Es un archivo de texto; no se conecta a ningún sistema. En macOS y Linux necesitas Python 3, que suele venir instalado.

```
# Windows (PowerShell)
curl.exe -sL https://raw.githubusercontent.com/tmforum-apis/TMF676_PaymentManagement/master/TMF676-Payment-v4.0.0.swagger.json -o tmf676.json
(Get-Content tmf676.json -Raw | ConvertFrom-Json).definitions.Payment.properties.PSObject.Properties.Name
(Get-Content tmf676.json -Raw | ConvertFrom-Json).definitions.Payment.required
(Get-Content tmf676.json -Raw | ConvertFrom-Json).paths.PSObject.Properties.Name

# macOS y Linux
curl -sL https://raw.githubusercontent.com/tmforum-apis/TMF676_PaymentManagement/master/TMF676-Payment-v4.0.0.swagger.json -o tmf676.json
python3 -c "import json; d=json.load(open('tmf676.json')); print(list(d['definitions']['Payment']['properties']))"
python3 -c "import json; d=json.load(open('tmf676.json')); print(d['definitions']['Payment']['required'])"
python3 -c "import json; d=json.load(open('tmf676.json')); print(list(d['paths']))"
```

1. En la primera lista, busca los campos que este capítulo nombra: `account`, `paymentMethod`, `totalAmount`, `channel`, `paymentItem` y `correlatorId`.
2. En la segunda, mira cuáles son obligatorios.
3. En la tercera, mira las rutas: las que terminan en `Event` son los avisos que la API puede mandar a otros sistemas.

**Qué observar:** solo dos campos son obligatorios, la cuenta y el medio de pago: un pago sin cuenta no se puede aplicar a nadie, y por eso los pagos sin referencia son un problema. `paymentItem` es la lista de facturas a las que se aplica el pago, y `correlatorId` es el identificador de la operación en el canal, que sirve para reconocer un aviso repetido. Las rutas `/refund` son las devoluciones, y `paymentCreateEvent` es el evento que avisa «llegó un pago». Al terminar, borra el archivo `tmf676.json`.

## Aplicar el pago: la factura más vieja primero, pagos parciales y anticipos

Registrar un pago no es lo mismo que **aplicarlo** (*payment allocation* o *cash application*), es decir, decidir qué deuda cancela. Con Carmen es fácil: tenía una sola factura abierta, de US$54,00, y pagó exactamente eso. La factura pasa a saldada y la cuenta queda en cero. Pero muchas veces el pago no coincide con nada.

**La factura más vieja primero.** La regla más común se llama en inglés *oldest first* o **FIFO** (*First In, First Out*, lo primero que entra es lo primero que sale): el dinero cancela primero la factura más antigua. Tiene una razón práctica: la cobranza mira la antigüedad de la deuda (capítulo 10), y lo que más preocupa es lo más viejo. Si un cliente debe marzo y abril y paga el monto de abril, con FIFO se cancela marzo y queda abril pendiente, que todavía no está tan atrasado.

Hay excepciones que el sistema debe conocer:

- **Facturas en disputa.** Si el cliente reclamó un cargo, ese monto se aparta y el pago no se aplica ahí hasta que se resuelva el reclamo.
- **Pago con destino explícito.** Si el cliente pagó una factura determinada, por ejemplo con el código de barras de esa factura, se respeta su elección.
- **Orden dentro de la factura.** Algunos operadores cancelan primero los impuestos o los cargos de terceros, por reglas contables o del país.

**Pagos parciales.** Un cliente que debe US$45 y paga US$30 deja US$15 pendientes. La factura pasa a «pagada en parte» y el saldo sigue venciendo. La pregunta delicada es si un pago parcial alcanza para no suspender o para reconectar. Cada operador lo decide con una regla escrita, por ejemplo «se reconecta si la deuda vencida que queda es menor que US$5» o «si el pago cubre la factura más vieja». Lo importante es que la regla esté en el sistema y que atención la conozca, porque es la pregunta que hará el cliente.

**Anticipos y saldos a favor.** Si el cliente paga más de lo que debe, o paga antes de que salga la factura, el sobrante queda como **saldo a favor** (*credit balance*) en la cuenta y se descuenta de la próxima factura. Para el operador ese dinero no es un ingreso todavía: es una deuda con el cliente, y así se registra en la contabilidad.

*Diagrama: **Cómo se aplica un pago.** Tres casos, uno por fila, con las facturas abiertas como barras ordenadas de la más vieja a la más nueva. Arriba, Carmen: un pago de US$54,00 cubre justo su factura de julio y la deja saldada. En el medio, un pago parcial: un cliente que debe marzo (US$45) y abril (US$45) paga US$60; la regla de la más vieja primero cancela marzo completa, aplica US$15 a abril y deja US$30 pendientes. Abajo, un anticipo: el cliente paga US$60 con una factura de US$45; el sobrante de US$15 queda como saldo a favor para la próxima. En gris, la factura en disputa, que la regla salta.* ([ver el diagrama](https://aaramirez.github.io/bss/09-pagos-y-conciliacion.html#09-diagrama-3))

## Conciliar con el banco: archivos, referencias y diferencias

Que el BSS haya registrado un pago no prueba que el dinero esté en el banco. La pasarela puede haber dicho «aprobado» y después revertirlo; el agente puede haber rendido menos de lo que cobró; una transferencia puede no haber llegado nunca. La **conciliación bancaria** (*bank reconciliation*) es comparar, todos los días, dos listas que deberían coincidir: los pagos que el BSS registró y los movimientos que el banco dice que entraron.

El banco entrega su lista como un **extracto** (*bank statement*) en un archivo. Muchos bancos de la región usan formatos propios, de texto con columnas de ancho fijo o separadas por comas. La norma internacional es **ISO 20022**, una familia de mensajes financieros en **XML** (*Extensible Markup Language*, lenguaje de marcado extensible); su mensaje de extracto diario se llama `camt.053` y cada movimiento trae el monto, la fecha de acreditación y los datos de referencia que vinieron con el pago. Sea cual sea el formato, cada línea responde a lo mismo: cuánto entró, cuándo y con qué referencia.

La conciliación compara en tres pasadas, de la más segura a la más dudosa:

1. **Por referencia y monto.** El movimiento dice `CF-48122` y US$45,00, un pago en efectivo en un agente, y el BSS tiene un pago de esa cuenta por ese monto. Coincide, y se marca.
2. **Por lote.** La pasarela o la red de agentes no depositan cada pago por separado: depositan un total por día. Ese total se compara con la suma de los pagos de ese canal ese día, con ayuda del **reporte de liquidación** (*settlement report*) que manda el canal, línea por línea.
3. **Por monto y fecha.** Lo que sobra se busca con reglas más flojas: mismo monto, fecha cercana, referencia parecida. Lo que encuentra esta pasada no se aplica solo: lo revisa una persona.

Lo que queda sin pareja son las **diferencias**, y casi siempre tienen una de cuatro causas:

- **Comisiones.** La pasarela deposita US$1.293,60 por pagos que suman US$1.320: descontó un 2 % de comisión. No es un error, pero hay que registrarlo como gasto, o la cuenta por cobrar nunca cuadra.
- **Tiempos.** El pago con tarjeta del viernes se liquida el lunes. El BSS lo tiene y el banco todavía no. Se espera y se vuelve a mirar.
- **Referencias equivocadas.** El cliente escribió mal su número, o no escribió nada.
- **Errores del canal.** Un agente rindió dos veces el mismo pago, o rindió de menos.

*Diagrama: **La conciliación de un día.** Cinco participantes: los canales (agentes, pasarela, débito), el BSS, el banco, el motor de conciliación y el analista de conciliación; el tiempo corre hacia abajo. Durante el día, ① los canales avisan cada pago al BSS, que lo registra y lo aplica. ② Por la noche llegan los reportes de liquidación de cada canal. ③ A la madrugada el banco entrega el extracto. ④ El motor cruza las tres listas en tres pasadas: referencia y monto, lote por canal y, al final, monto y fecha. ⑤ Lo que coincide queda conciliado. ⑥ Las diferencias van a una bandeja: comisiones, pagos que todavía no llegan, huérfanos y dobles. ⑦ El analista resuelve cada una y ⑧ el resultado del día pasa a la contabilidad. A la derecha, las fases: el día, la noche y la mañana siguiente.* ([ver el diagrama](https://aaramirez.github.io/bss/09-pagos-y-conciliacion.html#09-diagrama-4))

Pruébalo con un día de Fibra Ejemplo: el extracto del 2 de agosto, donde está la liquidación del pago de Carmen.

> **Laboratorio interactivo: Concilia el día**
>
> A la izquierda, el extracto del banco del 2 de agosto; a la derecha, los pagos que el BSS registró. Aprieta «Cruzar automático» y mira qué se concilia solo. Después, elige qué hacer con cada diferencia que queda y mira cuánto dinero queda sin explicar y cuántos clientes siguen apareciendo como deudores aunque pagaron.
>
> Datos inventados. Los montos llevan el impuesto de ejemplo incluido; la comisión de la pasarela, del 2 %, es un valor de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/bss/09-pagos-y-conciliacion.html#09-lab-1

### Práctica (en el navegador): Concilia dos listas en una hoja de cálculo

Abre una hoja de cálculo en línea (Google Sheets o Excel para la web) o la que tengas en la computadora. Vas a cruzar dos listas inventadas.

1. En la hoja 1 escribe el «extracto»: en la fila 1, los títulos «Referencia» y «Monto»; desde la fila 2, la referencia en la columna A y el monto en la B. Cinco filas: `CF-48133` 45,00; `CF-48226` 52,00; `CF-48572` 30,00; `PAGO INTERNET` 65,00; `CF-48365` 45,00.
2. En la hoja 2 escribe los «pagos del BSS» con el mismo formato: `CF-48133` 45,00; `CF-48226` 52,00; `CF-48527` 30,00; `CF-48365` 45,00; `CF-48365` 45,00.
3. En la hoja 1, en C2, busca la referencia en la hoja 2: `=BUSCARX(A2;Hoja2!A:A;Hoja2!B:B;"NO ESTÁ")` (en inglés, `=XLOOKUP(A2,Sheet2!A:A,Sheet2!B:B,"NO ESTÁ")`; según tu configuración, el separador es punto y coma o coma). Cópiala hasta C6.
4. En D2 compara: `=SI(C2=B2;"conciliado";"revisar")`, y cópiala hasta D6.
5. En la hoja 2, en C2, cuenta cuántas veces aparece cada referencia: `=CONTAR.SI(A:A;A2)` (en inglés, `=COUNTIF(A:A,A2)`), y cópiala hasta C6.

**Qué observar:** tres filas salen «conciliado»: `CF-48133`, `CF-48226` y también `CF-48365`, porque BUSCARX se queda con la primera coincidencia y no ve que hay dos. `CF-48572` no existe en el BSS, pero hay un pago de `CF-48527` por el mismo monto: dos dígitos invertidos, el error de tipeo más común. `PAGO INTERNET` no tiene referencia y no se puede aplicar a nadie: es un pago huérfano. El doble solo aparece con el CONTAR.SI de la hoja 2: `CF-48365` cuenta 2, y el extracto trae un solo pago. La fórmula encuentra las coincidencias exactas; las diferencias siempre las resuelve una persona con reglas.

## Pagos huérfanos y pagos dobles

Las dos diferencias que más le cuestan al operador, en dinero y en reclamos, son opuestas.

Un **pago huérfano** (*unidentified payment* o *unapplied cash*) es dinero que entró al banco y no se sabe de quién es: una transferencia con la referencia «PAGO INTERNET», un número de cliente con dos dígitos invertidos, un depósito en ventanilla sin datos. Mientras nadie lo identifique, el cliente que pagó sigue apareciendo como deudor, recibe avisos de cobranza y puede terminar suspendido. El dinero no se pierde: va a una **cuenta transitoria** (*suspense account*), que los contadores llaman «partidas por identificar», y queda ahí hasta que alguien lo reclame o lo encuentre.

Se buscan con pistas: el mismo monto que una factura abierta, la fecha, el nombre del titular de la cuenta de origen si el banco lo informa, y sobre todo el reclamo del cliente, que llama con su comprobante. Por eso es tan importante que atención pueda consultar la bandeja de partidas por identificar: el cliente que dice «pagué el 3 por transferencia» casi siempre tiene razón.

La mejor defensa es que el error no pueda pasar:

- **Referencias con dígito verificador.** Un número de cuenta con un dígito de control al final, calculado con una fórmula a partir de los demás, hace que un error de tipeo produzca un número inválido, y el banco o el agente lo rechazan en el momento.
- **Pago con la referencia ya escrita.** El código de barras de la factura, el código QR o el enlace de pago del WhatsApp llevan la cuenta y el monto: el cliente no escribe nada.
- **Consulta en línea en el agente.** Si el agente consulta la deuda antes de cobrar, ve el nombre del titular y no puede cobrarle a una cuenta que no existe.

Un **pago doble** (*duplicate payment*) es lo contrario: dinero aplicado dos veces. Tiene dos orígenes muy distintos.

**El cliente pagó dos veces.** Pagó en la app y, por las dudas, también en el agente. El dinero existe dos veces. El sobrante queda como saldo a favor, y el cliente elige: que se descuente de la próxima factura o que se lo devuelvan. La **devolución** (*refund*) es otro movimiento de dinero, con su propio registro en el BSS y en la contabilidad.

**El canal avisó dos veces.** El dinero existe una sola vez, pero el BSS lo registró dos. Pasa cuando un aviso se repite: la pasarela no recibió el «recibido» del BSS y reintentó, o el agente reenvió el archivo de ayer. Si el BSS no se da cuenta, la cuenta del cliente queda con un saldo a favor que no existe, y la conciliación del banco no cuadra. La defensa técnica es la **idempotencia** (*idempotency*): procesar dos veces el mismo aviso debe dar el mismo resultado que procesarlo una. Se logra guardando el identificador de la operación en el canal, el `correlatorId` de la práctica anterior, y rechazando el segundo aviso que llegue con el mismo número.

> **Un caso real.** Un operador FTTH de la región conectó su BSS a una pasarela nueva. La pasarela avisaba cada pago con una llamada al BSS y, si no recibía respuesta en pocos segundos, la repetía. Un día de mucho tráfico, el BSS respondía lento y muchas llamadas se repitieron. El BSS registró cada aviso como un pago nuevo. Los clientes afectados quedaron con saldos a favor que no existían, y algunos ni siquiera recibieron la factura siguiente, porque el sistema creyó que ya estaba pagada. Lo descubrió la conciliación: la pasarela había depositado bastante menos de lo que el BSS decía haber cobrado. La corrección fue doble: rechazar todo aviso con un identificador de operación ya registrado, y conciliar cada día la suma del canal antes de dar por buenos sus pagos. La lección: un aviso de pago se va a repetir alguna vez, y el sistema tiene que estar preparado.

## Del pago a la reconexión: el evento que dispara la orden al OSS

Volvamos a Marcos Ibáñez, de la casa 37 de Las Acacias. Su factura de marzo, de US$45,00 (el «Hogar 500», con el impuesto incluido), venció el 16 de marzo. El 31, el día +15, el BSS lo suspendió: su conexión quedó en 1 Mbps y con portal cautivo, una página que solo le deja pagar. El 5 de abril, día +20, a las 17:40, Marcos paga en efectivo en el kiosco de la esquina, que es agente de cobro de Fibra Ejemplo. Guarda el comprobante, vuelve a casa y prueba. Sigue en 1 Mbps.

Lo que pasa entre el kiosco y la red es una cadena de cinco eslabones:

1. **El agente informa el pago.** En línea, en el momento; o en el archivo de rendición de la noche.
2. **El BSS registra y aplica el pago.** La factura de marzo queda saldada.
3. **El BSS publica el evento** «pago registrado en la cuenta `CF-48037`».
4. **La cobranza evalúa la cuenta.** ¿Le queda deuda vencida que justifique seguir suspendido? Si no, cierra el caso de mora y genera una **orden de reconexión** (*reconnection order* o *resume order*).
5. **El OSS ejecuta la orden.** El OSS la convierte en una orden de servicio y actualiza la ficha del cliente en el **RADIUS** (*Remote Authentication Dial-In User Service*, el servidor que guarda el perfil de cada cliente). Su servicio de órdenes, el único que manda CoA, le pide al BNG que devuelva el perfil normal: un mensaje del protocolo RADIUS que cambia la sesión abierta sin cortarla. Cómo funciona eso por dentro está en el capítulo [«Cambiar en caliente»](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html) del curso BNG; el servicio de órdenes, en [Automatizar el BNG](https://aaramirez.github.io/automatizacion-del-bng/08-el-servicio-de-ordenes.html), y el proceso técnico de la orden, en el curso [OSS](https://aaramirez.github.io/oss/temario.html).

Los eslabones 2 a 5 duran segundos si están automatizados. El que decide la espera de Marcos es el primero.

**Con integración en línea**, el sistema del kiosco le pregunta al BSS la deuda de Marcos, cobra, confirma el pago con una llamada a la API y le imprime el comprobante. A las 17:43 la sesión de Marcos ya tiene otra vez su perfil `PLAN-500`. Para cuando llega a casa, navega.

**Con integración por archivo**, el kiosco cobra sin consultar a nadie. A las 23:00 la red de cobro le manda a Fibra Ejemplo el archivo con todos los pagos del día. El BSS lo procesa en el lote de la madrugada, aplica los pagos hacia las 5:00, y el lote de reconexiones sale a las 6:00. Marcos pasa la noche en 1 Mbps, después de haber pagado. Lo más probable es que llame, enojado, y con razón.

Hay una tercera cosa que puede salir mal, aunque todo lo anterior funcione: que la orden llegue al BNG y el BNG la rechace con un **NAK** (*negative acknowledgement*, respuesta negativa) en lugar del **ACK** (*acknowledgement*, acuse de recibo), y nadie lo note. Un BSS bien hecho no da la reconexión por cumplida cuando manda la orden, sino cuando el OSS confirma que la red contestó «hecho». Y cada noche compara la lista de cuentas al día con la lista de sesiones suspendidas: cualquiera que esté en las dos es un cliente que pagó y sigue cortado.

*Diagrama: **Del pago a la reconexión de Marcos, en línea y por archivo.** Cinco participantes: Marcos y el agente de cobro, el BSS (pagos y cobranza), el OSS, el BNG y la casa 37; el tiempo corre hacia abajo. Arriba, en línea: ① a las 17:40 el agente consulta la deuda y confirma el pago al BSS, ② el BSS aplica el pago y publica el evento, ③ la cobranza manda la orden de reconexión al OSS, ④ el OSS manda el CoA con `PLAN-500` al BNG, ⑤ el BNG contesta ACK y ⑥ a las 17:43 la casa navega. Abajo, por archivo: ⑦ el archivo de rendición sale a las 23:00, ⑧ el lote aplica los pagos a las 5:00 y ⑨ la reconexión sale en el lote de las 6:00. A la derecha, la espera de Marcos en cada caso: tres minutos o más de doce horas.* ([ver el diagrama](https://aaramirez.github.io/bss/09-pagos-y-conciliacion.html#09-diagrama-5))

Mueve el canal y la hora del pago, y mira cuánto espera Marcos.

> **Laboratorio interactivo: Del pago a la reconexión**
>
> Elige por dónde paga Marcos, a qué hora y si el BNG contesta bien. Mira en la línea de tiempo cada eslabón de la cadena, cuánto espera Marcos desde que paga hasta que navega y qué probabilidad hay de que llame a atención mientras tanto.
>
> Los horarios de los lotes y la probabilidad de llamada son de un modelo didáctico, no de un operador real.
>
> Se usa en la página: https://aaramirez.github.io/bss/09-pagos-y-conciliacion.html#09-lab-2

> **En la práctica.** Cuando un cliente llama y dice «pagué y sigo sin Internet», Lucía, en atención, sigue un orden que ahorra tiempo. ¿El pago está registrado en la cuenta? Si no, ¿por qué canal pagó? Si fue por un agente con archivo, el pago aparece a la mañana siguiente, y lo honesto es decirlo; si fue por transferencia, puede estar en la bandeja de partidas por identificar, y su comprobante sirve para encontrarlo. Si el pago está y la cuenta está al día, ¿salió la orden de reconexión y volvió confirmada? Si no volvió, el caso es para el área técnica. Lo que nunca conviene es pedirle al cliente que pague otra vez «por las dudas»: es fabricar un pago doble.

## Cuentas por cobrar y el sistema contable (el ERP, en «Sistemas ERP»)

Para finanzas, cada factura emitida y cada pago recibido son movimientos de las **cuentas por cobrar** (*accounts receivable*), lo que los clientes le deben al operador. El BSS lleva el detalle cliente por cliente, factura por factura: es un **libro auxiliar** (*subledger*), y por eso se dice que la facturación es el auxiliar de cuentas por cobrar. El **sistema contable** del operador, que suele ser parte del ERP, lleva el **libro mayor** (*general ledger*), con los totales de toda la empresa. Cómo funciona un ERP por dentro es tema del curso [Sistemas ERP](https://aaramirez.github.io/sistemas-erp/temario.html).

El BSS no le manda al ERP cien mil facturas y cien mil pagos: le manda un resumen diario en forma de **asientos contables** (*journal entries*), agrupado por concepto. En términos simples, sin entrar en reglas contables:

| Hecho del día | Qué sube | Qué baja o se compensa |
|---|---|---|
| Se emite el ciclo del día 8 | Lo que los clientes deben (cuentas por cobrar) | Se reconoce el ingreso y el impuesto que se le debe al fisco |
| Los clientes pagan | El dinero en el banco | Lo que los clientes deben |
| La pasarela cobra su comisión | Un gasto de comisiones | El dinero que se esperaba recibir |
| Un cliente paga de más | El dinero en el banco | Se registra una deuda con el cliente (saldo a favor) |
| Entra un pago huérfano | El dinero en el banco | La cuenta transitoria, hasta identificarlo |

Al cierre de cada mes, finanzas compara los dos libros: la suma de todas las deudas cliente por cliente en el BSS tiene que ser igual al saldo de cuentas por cobrar en el mayor. Si no lo es, hay un pago, una factura o un ajuste que llegó a un lado y no al otro. Es la misma lógica del capítulo 1: el dinero se escapa entre los sistemas, y se encuentra cruzándolos.

Las cuentas por cobrar también son la entrada de la cobranza. La pregunta «¿cuánto nos deben y desde cuándo?» se responde ordenando ese libro auxiliar por antigüedad, y ese es el punto de partida del capítulo 10.

La idea con la que cierra este capítulo es simple de decir y difícil de cumplir: **un pago que no se concilia es un cliente que pagó y sigue cortado.**

### Pruébate

- **¿Qué tres cosas hace el BSS con cada pago que recibe?**
  Respuesta: Lo registra (quién, cuánto, cuándo, por qué canal y con qué identificador), lo aplica a una o varias facturas y publica un evento para que la cobranza, el OSS y el CRM se enteren.
- **Un cliente debe marzo y abril, de US$45 cada una, y paga US$60. ¿Qué queda pendiente con la regla de la factura más vieja primero?**
  Respuesta: Marzo queda saldada, a abril se aplican US$15 y quedan US$30 pendientes.
- **La pasarela depositó menos de lo que el BSS dice que se cobró con tarjeta ese día. ¿Cuáles son las dos causas más probables?**
  Respuesta: La comisión de la pasarela, que se descuenta del depósito, y pagos que todavía no se liquidaron por los tiempos del canal. También puede haber avisos duplicados registrados como pagos nuevos.
- **¿Qué es un pago huérfano y qué le pasa al cliente que lo hizo?**
  Respuesta: Dinero que entró al banco sin que se sepa de quién es. Va a una cuenta transitoria y, mientras nadie lo identifique, el cliente sigue apareciendo como deudor, recibe avisos y puede ser suspendido.
- **¿Por qué la idempotencia evita pagos dobles?**
  Respuesta: Porque el BSS guarda el identificador de cada operación del canal y rechaza un segundo aviso con el mismo número: procesar dos veces el mismo aviso da el mismo resultado que procesarlo una.
- **Marcos pagó a las 17:40 en un agente. ¿Por qué con integración por archivo sigue suspendido hasta la mañana?**
  Respuesta: Porque el BSS se entera del pago recién cuando llega el archivo de la noche y lo procesa en el lote de la madrugada; la reconexión sale en el lote de la mañana.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se calcula un dígito verificador con el algoritmo de módulo 10 (Luhn) y qué errores de tipeo detecta y cuáles no?
   Pista: busca «algoritmo de Luhn» y «dígito verificador módulo 11».
2. ¿Qué otros mensajes de la familia ISO 20022 usan las empresas para conciliar, además del `camt.053`?
   Pista: busca «camt.052 camt.054 diferencia».
3. ¿Qué es un contracargo (*chargeback*) y qué le pasa al pago de un cliente que lo pide a su banco después de pagar con tarjeta?
   Pista: busca «contracargo tarjeta de crédito plazo».
4. ¿Cómo reparte la NIIF 15 el descuento de una promoción de tres meses entre todos los meses de un contrato con permanencia de 12?
   Pista: busca «NIIF 15 asignación del precio de la transacción descuentos».
5. ¿Cómo firma una pasarela sus avisos de pago con HMAC y cómo comprueba el BSS que un aviso no fue falsificado?
   Pista: busca «webhook firma HMAC verificación».

### Para saber más

- [Corte y reconexión, capítulo 44 de Cómo funciona un telco](https://aaramirez.github.io/telco/44-corte-y-reconexion.html) · lectura
- [Cambiar en caliente: el CoA y el portal de pago, del curso BNG](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html) · curso
- [TMF676 Payment Management API (TM Forum en GitHub, inglés)](https://github.com/tmforum-apis/TMF676_PaymentManagement) · referencia
- [TMF678 Customer Bill Management API (TM Forum en GitHub, inglés)](https://github.com/tmforum-apis/TMF678_CustomerBill) · referencia
- [Bank reconciliation (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Bank_reconciliation) · lectura
- [ISO 20022 (Wikipedia, inglés)](https://en.wikipedia.org/wiki/ISO_20022) · lectura
