---
titulo: "Prepago y postpago por dentro: saldo, recargas y crédito"
curso: "BSS: los sistemas del negocio del operador"
posicion: "Capítulo 08 de 13"
url: https://aaramirez.github.io/bss/08-prepago-y-postpago.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Prepago y postpago por dentro: saldo, recargas y crédito

*Carmen usa el servicio y paga después; su vecino Diego paga antes y usa lo que pagó. Parece un detalle de cobro, pero cambia los sistemas que intervienen, el dinero que entra a la caja, quién asume el riesgo y quién decide cortar. Este capítulo abre la billetera del prepago y la compara con el crédito del postpago.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/08-prepago-y-postpago.html.

Diego Salas vive en la casa 96 de Las Acacias, tres cuadras más allá de Carmen. Trabaja por su cuenta y cobra cuando termina cada encargo, así que no quiere un contrato con débito automático ni una factura que llegue el día menos pensado. Cuando Fibra Ejemplo lanzó su línea prepago, la tomó: «Prepago 200», 30 días de Internet a 200 megas por US$32, con el impuesto incluido y sin permanencia. Cada mes pasa por el almacén de la esquina, paga en efectivo y sigue navegando.

Para Diego y para Carmen la fibra es la misma: la misma **OLT** (*Optical Line Terminal*, terminal de línea óptica: el equipo de la central que reparte la fibra), la misma clase de **ONT** (*Optical Network Terminal*, terminal de red óptica: el equipo de la casa) y la misma velocidad que podría tener cualquier vecino. Lo que cambia es todo lo que hay detrás del cobro. Carmen tiene una cuenta de facturación, un ciclo, una factura y, si un día no paga, una cobranza que decide qué hacer. Diego tiene una **billetera** con saldo y una fecha de vencimiento, y nadie lo llama para cobrarle: cuando su tiempo se acaba, un sistema lo pasa al portal de recarga en el mismo segundo.

En Fibra Ejemplo todo es postpago salvo esta línea. Este capítulo la usa para mostrar cómo funciona un prepago por dentro.

## La analogía del gimnasio: membresía mensual o pase por días

> **Imagínalo así.** Un gimnasio puede cobrar de dos maneras. Con la **membresía mensual**, el socio entra todo el mes y paga después, con la cuota que le cargan a la tarjeta; si la tarjeta falla, el gimnasio lo llama, le da unos días y, al final, le cierra la puerta. Con el **pase por días**, el cliente compra diez días en la recepción y entra mientras le queden; el torniquete no le pregunta a nadie: cuando el pase vence, no abre. El primero tiene que perseguir a los que no pagan. El segundo nunca persigue a nadie, pero cada vez que un pase vence corre el riesgo de que el cliente no vuelva.

En telecomunicaciones, la membresía es el **postpago** (*postpaid*): el cliente usa el servicio y paga después, contra una factura. El pase es el **prepago** (*prepaid*): el cliente paga antes y usa lo que pagó. El capítulo 44 de «Cómo funciona un telco», [Corte y reconexión](https://aaramirez.github.io/telco/44-corte-y-reconexion.html), recorre el ciclo de cobro de punta a punta y muestra los dos modelos desde la red y desde el cliente. Aquí se abren los sistemas del negocio que los hacen funcionar.

La diferencia de fondo es **quién asume el riesgo**. En el postpago, el operador **presta**: entrega un mes de servicio y confía en que el cliente pague después. Si no paga, pierde ese dinero. En el prepago, el cliente **adelanta**: el operador ya cobró y lo único que arriesga es que el cliente no vuelva a recargar.

*Diagrama: **Prepago y postpago, frente a frente.** Arriba, dos líneas de tiempo de un mes. En la de Carmen, postpago, el servicio corre todo el mes, la factura sale en el corte y el pago llega días después: el dinero va detrás del servicio. En la de Diego, prepago, la recarga llega primero y el servicio corre mientras dura la vigencia: el dinero va delante. Abajo, una tabla compara los dos modelos: cuándo entra el dinero, quién asume el riesgo, quién decide cortar, qué sistema es el centro del cobro y qué registra (lo que el cliente debe o lo que tiene).* ([ver el diagrama](https://aaramirez.github.io/bss/08-prepago-y-postpago.html#08-diagrama-1))

## La billetera del cliente: saldo en dinero, en días y en datos

En el postpago, el corazón del cobro es la cuenta de facturación: un registro de lo que el cliente **debe**. En el prepago, el corazón es la **billetera** (*wallet*, también llamada **saldo** o *balance*): un registro de lo que el cliente **tiene**. Cada vez que paga, la billetera sube; cada vez que usa, baja; y cuando llega a cero, o cuando se acaba el tiempo, el servicio se detiene.

Una billetera no guarda un solo número. Guarda varios **cubos** (*buckets*), cada uno con su unidad y su fecha de vencimiento:

- **Saldo en dinero.** Dólares que el cliente recargó y todavía no gastó. Sirve para comprar paquetes o, en telefonía, para pagar llamadas minuto a minuto.
- **Saldo en días.** El derecho a usar un servicio hasta una fecha y hora. Es el cubo que importa en la fibra prepago: Diego no compra megas ni minutos, compra 30 días de «Prepago 200».
- **Saldo en datos o en minutos.** Gigabytes o minutos con un vencimiento, típicos de los celulares prepago. En la fibra de Fibra Ejemplo no se usan, porque la navegación es ilimitada, pero el mismo sistema los soportaría.

Cuando Diego paga US$35 en el almacén, su cubo de dinero sube a US$35. El sistema compra enseguida el paquete de 30 días: el cubo de dinero baja a US$3 y el cubo de días se llena hasta dentro de 30 días, a la misma hora. Esos US$3 de vuelto quedan guardados para la próxima recarga.

*Diagrama: **La billetera de Diego.** En el centro, la billetera del cliente 48460 con tres cubos. El de dinero tiene US$3 y no vence mientras la línea siga viva. El de días dice «Prepago 200, vigente hasta el 20 de enero a las 18:40». El de datos aparece en gris: la fibra no lo usa, un celular prepago sí. Alrededor, las cuatro operaciones que cambian la billetera, con el nombre que les da la **API** (*Application Programming Interface*, interfaz de programación) de TM Forum: recargar (`topupBalance`) suma dinero, reservar (`reserveBalance`) aparta el precio del paquete, que se descuenta al confirmar la compra, ajustar (`adjustBalance`) corrige a mano con un motivo y vencer pasa un cubo a «expirado». Cada operación queda en el historial (`balanceActionHistory`).* ([ver el diagrama](https://aaramirez.github.io/bss/08-prepago-y-postpago.html#08-diagrama-2))

La billetera no es un invento de cada fabricante. TM Forum publica una API para ella, la **TMF654** (*Prepay Balance Management*, gestión de saldos prepago), con los cubos y las operaciones que acabas de ver. Míralos en la especificación pública.

### Práctica (en la terminal): Abre la billetera según TM Forum

Vas a descargar la especificación pública de la API TMF654 desde el repositorio de TM Forum en GitHub y listar qué guarda un cubo y qué guarda una recarga. Solo lee un archivo de texto; no se conecta a ningún sistema.

```
# Windows (PowerShell)
$u = 'https://raw.githubusercontent.com/tmforum-apis/TMF654_PrepayBalanceManagement/main/TMF654-PrepayBalance-v4.0.0.swagger.json'
(Invoke-RestMethod $u).definitions.Bucket.properties.PSObject.Properties.Name
(Invoke-RestMethod $u).definitions.UsageType.enum
(Invoke-RestMethod $u).definitions.TopupBalance.properties.PSObject.Properties.Name

# macOS y Linux
curl -s https://raw.githubusercontent.com/tmforum-apis/TMF654_PrepayBalanceManagement/main/TMF654-PrepayBalance-v4.0.0.swagger.json -o tmf654.json
python3 -c "import json; d=json.load(open('tmf654.json')); print('\n'.join(d['definitions']['Bucket']['properties']))"
python3 -c "import json; d=json.load(open('tmf654.json')); print(d['definitions']['UsageType']['enum'])"
python3 -c "import json; d=json.load(open('tmf654.json')); print('\n'.join(d['definitions']['TopupBalance']['properties']))"
```

1. En los campos del cubo (`Bucket`), busca lo que queda (`remainingValue`), el tipo de saldo (`usageType`), la vigencia (`validFor`) y el estado (`status`).
2. Mira la lista de tipos de saldo y busca cuál corresponde al dinero de Diego.
3. En los campos de la recarga (`TopupBalance`), busca el canal (`channel`), el medio de pago (`paymentMethod`), el cupón (`voucher`) y la marca de recarga automática (`isAutoTopup`). Si usaste macOS o Linux, borra `tmf654.json` al terminar.

**Qué observar:** el tipo de saldo puede ser `monetary` (dinero), `data`, `voice`, `sms` u `other`: un mismo sistema guarda dólares, gigabytes y minutos con las mismas reglas. Cada cubo tiene su propio `validFor`, y por eso el dinero y los días de Diego pueden vencer en fechas distintas. Y la recarga guarda por qué canal entró, el dato que después permite conciliar con cada comercio y pagarle su comisión.

## Recargas: comercios, apps, agentes y pasarelas

Una **recarga** (*top-up*) es un pago que entra a la billetera en lugar de cancelar una factura. Diego puede recargar por varios caminos, y cada uno tiene un sistema distinto detrás:

| Canal | Cómo paga Diego | Quién le habla al BSS | Costo para el operador |
|---|---|---|---|
| Comercio (almacén, farmacia) | Efectivo en el mostrador | Un **agregador de recargas**, la red que conecta miles de terminales de comercios | Comisión por recarga, de ejemplo 5 % |
| App de Fibra Ejemplo | Tarjeta o billetera digital | Una **pasarela de pago** (*payment gateway*), el servicio que procesa la tarjeta | Comisión de la pasarela |
| Agente bancario o corresponsal | Efectivo en un punto de pago | El banco o la red de agentes, por API o por archivo | Comisión por transacción |
| Banca en línea | Transferencia con su número de cliente como referencia | El banco, por archivo o en línea | Costo bancario |

El camino del comercio es el más común en prepago, y vale la pena seguirlo mensaje por mensaje, mientras Diego espera su comprobante.

*Diagrama: **La recarga del 22 de febrero, mensaje por mensaje.** Seis participantes: Diego, el comercio con su terminal, el agregador de recargas, la billetera del BSS, el **OSS** (*Operations Support Systems*, los sistemas que operan la red), con su servicio de órdenes y el **RADIUS** (*Remote Authentication Dial-In User Service*, el servidor que guarda el perfil de cada cliente), y el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que controla la navegación; el tiempo corre hacia abajo. En el pago (① y ②), Diego paga US$32 en efectivo y la terminal manda la recarga al agregador con su número de cliente, 48460, y un identificador único. En la acreditación (③ y ④), el agregador llama a la billetera (`topupBalance`) y la billetera suma el saldo, compra 30 días y fija la vigencia nueva. En la reconexión (⑤ a ⑦), como Diego estaba en el portal de recarga, la billetera le pide la reconexión al OSS; el servicio de órdenes deja su ficha del RADIUS en `PLAN-200` y le manda al BNG un **CoA** (*Change of Authorization*, cambio de autorización), y el BNG confirma con un ACK (*acknowledgement*, acuse de recibo). En la confirmación (⑧ y ⑨), la billetera responde «aplicada» y la terminal imprime el comprobante; Diego recibe un **SMS** (*Short Message Service*, mensaje de texto) con su vigencia nueva. A la derecha, el tiempo de cada fase: segundos.* ([ver el diagrama](https://aaramirez.github.io/bss/08-prepago-y-postpago.html#08-diagrama-3))

Tres detalles técnicos separan una recarga bien hecha de una que genera reclamos:

- **El identificador único.** Si la red del comercio falla después de cobrar, la terminal reintenta. Sin un identificador que la billetera reconozca, el reintento se aplica dos veces. Con él, la billetera ve que esa recarga ya entró y responde «ya aplicada». A esa propiedad se le llama **idempotencia** (*idempotency*): repetir el mismo pedido no cambia el resultado.
- **La reversa.** Si el comerciante se equivocó de número, la recarga se **revierte** (*reversal*) dentro de un plazo corto, con el mismo identificador.
- **La conciliación.** Al final del día, el agregador manda un archivo con todas las recargas que cobró y el operador lo cruza con las que entraron a la billetera. Las diferencias se investigan y la comisión se paga sobre lo conciliado. Es el mismo trabajo del [capítulo 9](https://aaramirez.github.io/bss/09-pagos-y-conciliacion.html), con otro archivo.

Las pasarelas, los datos de tarjeta y sus normas de seguridad son tema del curso [Pasarelas de pago](https://aaramirez.github.io/pasarelas-de-pago/).

## Vigencia y vencimiento: qué pasa con el saldo que no se usó

La **vigencia** (*validity period*) es la fecha y hora hasta la que el cliente puede usar lo que compró. En Fibra Ejemplo, los 30 días de «Prepago 200» corren desde el momento de la compra: si Diego recargó el 21 de diciembre a las 18:40, su vigencia termina el 20 de enero a las 18:40.

Alrededor de ese momento, Fibra Ejemplo tiene reglas fijas. Son de ejemplo, como todas las del curso:

1. **Tres días antes**, un SMS y un WhatsApp: «Tu Internet vence el miércoles a las 18:40. Recarga en la app o en cualquier comercio con tu número de cliente 48460».
2. **Un día antes**, el mismo aviso, y una notificación en la app.
3. **Al vencer**, si hay saldo suficiente y Diego activó la **renovación automática** (*auto-renewal*), la billetera compra otros 30 días sola. Si no, el servicio pasa al **portal de recarga**: el BNG solo deja entrar a la página de recarga y a la app, igual que el portal cautivo de la suspensión postpago.
4. **A los 30 días en el portal sin recargar**, la línea se da de **baja** y se agenda el retiro de la ONT, que es del operador y está en comodato, como la de Carmen.

¿Y los US$3 que le sobraron a Diego? Ese es el saldo que no se usó, y su destino depende de las reglas del operador y de la ley de cada país. Fibra Ejemplo lo conserva mientras la línea esté viva y lo suma a la próxima recarga; si la línea se da de baja, el saldo **vence** (*expires*). Al dinero que se cobró y que el cliente nunca usará, los contadores le dicen en inglés *breakage* (lo que «se rompe» y no se consume). En algunos países la regulación obliga a devolverlo o a conservarlo un plazo mínimo; por eso las reglas de vencimiento viven en el catálogo, con fecha y responsable, y no escritas en el código.

*Diagrama: **La vida de una vigencia.** Una línea de tiempo con el vencimiento de Diego en el centro (día 0). Antes, en verde, el servicio normal con dos avisos: el día −3 y el día −1. En el día 0 la línea se divide en dos caminos. Arriba, «recarga a tiempo o renovación automática»: la vigencia se extiende 30 días sin corte. Abajo, «sin saldo»: el servicio pasa al portal de recarga, en ámbar; si Diego recarga en ese tramo, vuelve en segundos; si llega el día +30 sin recargar, la línea se da de baja, se ordena el retiro de la ONT y el saldo que quedaba vence, en gris.* ([ver el diagrama](https://aaramirez.github.io/bss/08-prepago-y-postpago.html#08-diagrama-4))

Pruébalo tú: maneja la billetera de Diego durante cuatro meses.

> **Laboratorio interactivo: Billetera**
>
> Diego empieza con US$3 de saldo y 30 días de «Prepago 200». Avanza los días, recarga por el comercio o por la app, compra días con el saldo y activa o desactiva la renovación automática. Mira en la línea de tiempo cuándo llegan los avisos, cuándo pasa al portal de recarga, cuándo vuelve y, si lo dejas, cuándo se da de baja y qué pasa con su saldo.
>
> «Prepago 200»: 30 días por US$32 (precio de ejemplo, con el impuesto incluido). Verde: navega. Naranja: portal de recarga. Gris: baja. Azul: recargas; rosado: avisos. Con la renovación automática apagada, el servicio vence aunque haya saldo en la billetera.
>
> Se usa en la página: https://aaramirez.github.io/bss/08-prepago-y-postpago.html#08-lab-1

## Límite de crédito y planes mixtos

Entre «pagar todo antes» y «pagar todo después» hay muchas posiciones intermedias, y casi todas se arman con dos herramientas: el **límite de crédito** y la combinación de cubos.

El **límite de crédito** (*credit limit*) es la deuda máxima que el operador le acepta a una cuenta postpago antes de restringir el servicio. Para un cliente sin historia, con una evaluación de crédito floja en la venta (capítulo 3), el operador puede ofrecer postpago con un límite bajo: si la deuda vencida lo supera, se suspende sin esperar el día +15 de la política normal.

Hay una variante que protege al cliente y al operador a la vez: el **límite de consumo** (*spending limit*) sobre lo que se cobra por uso. Carmen paga su plan fijo, pero las llamadas internacionales se cobran por minuto y según el destino. Si alguien le hackea la línea y hace llamadas a números de tarifa especial, la factura puede llegar a cientos de dólares. Con un límite de consumo de voz, por ejemplo de US$20 al mes, la llamada que lo pasaría se bloquea en el momento. Ese bloqueo no lo puede hacer la facturación, que trabaja al cierre del mes: lo hace el cobro en línea, como verás en la última sección. El fraude telefónico se cuenta en el capítulo 22 de «Cómo funciona un telco», [Voz sobre IP](https://aaramirez.github.io/telco/22-voz-sobre-ip.html).

Con esas piezas se arman los **planes mixtos** (*hybrid plans*):

| Modelo | Cómo funciona | Qué sistema manda |
|---|---|---|
| Postpago con límite | Contrato mensual y factura, con suspensión automática al pasar cierto monto de deuda | Facturación, con una regla de cobranza más estricta |
| Plan fijo con recargas | Una cuota mensual en la factura y extras que se compran por adelantado: un día a 1.000 megas, una IP fija por una semana | Facturación para la cuota; billetera para los extras |
| Prepago con renovación automática | El cliente deja una tarjeta y la recarga se hace sola al vencer | Billetera, con una recarga programada |
| Pago por días o por semana | Vigencias cortas a precio proporcional | Billetera |

Todos usan las mismas piezas: una cuenta con factura, una billetera con cubos y reglas en el catálogo. Un BSS **convergente** (*convergent*) maneja las dos en la misma cuenta, y el cliente puede pasar de prepago a postpago sin perder su número ni su historia.

## Para finanzas: ingreso diferido y flujo de caja en cada modelo

**Caja e ingreso no son lo mismo.** La **caja** (*cash*) es el dinero que entra al banco. El **ingreso** (*revenue*) es lo que el operador ya ganó porque ya prestó el servicio. Cuando Diego compra sus 30 días el 21 de diciembre, el operador ya cobró los US$32, pero todavía no ganó nada: le debe a Diego 30 días de Internet. Ese dinero cobrado y no ganado se registra como **ingreso diferido** (*deferred revenue*), que en contabilidad es una deuda con el cliente, un pasivo. Día a día, a medida que Diego navega, una parte pasa de diferido a ganado: 32 ÷ 30, unos US$1,07 por día. Al cierre de diciembre, el operador ganó 11 días (US$11,73) y todavía debe 19 (US$20,27). Las normas contables lo exigen así; la internacional que lo regula es la **NIIF 15** (*IFRS 15, Revenue from Contracts with Customers*).

El postpago de Fibra Ejemplo también tiene ingreso diferido, porque los cargos fijos se cobran por adelantado: la factura de Carmen del 8 de diciembre cobra hasta el 7 de enero, y al cierre de diciembre una parte todavía no se ganó. La voz, en cambio, va al revés: Carmen llama en diciembre y se le factura en enero. Ese ingreso ganado y todavía no facturado se registra como **ingreso devengado no facturado** (*unbilled revenue*), un activo.

La diferencia grande está en cuándo llega el dinero y en cuánto no llega nunca:

- **Prepago.** La caja llega antes del servicio y completa, menos la comisión del canal. No hay **deuda incobrable** (*bad debt*), porque nadie usa sin pagar. Pero el ingreso es menos predecible: los días que Diego pasa en el portal antes de recargar son días sin ingreso, y las bajas son más frecuentes, porque no hay permanencia ni contrato.
- **Postpago.** La caja llega después de la factura, en el mejor caso el día del vencimiento y, para los morosos, semanas más tarde. Una parte no llega nunca y se **castiga** (*write-off*) como incobrable (capítulo 10). A cambio, el cliente se queda más tiempo y el ingreso de cada mes es casi el mismo.

### Práctica (en el navegador): Reconoce el ingreso de Diego mes a mes

Vas a hacer el trabajo de contabilidad con los tres primeros paquetes de Diego. Abre una hoja de cálculo en blanco (Google Sheets, Excel en la web o LibreOffice Calc) y copia esta tabla desde la celda A1. Cada paquete cuesta US$32 por 30 días; las columnas C a F dicen cuántos de esos días caen en cada mes. El segundo se compró a tiempo; el tercero, tres días tarde, el 22 de febrero.

| Paquete | Precio | Días en dic | Días en ene | Días en feb | Días en mar |
|---|---|---|---|---|---|
| 21 dic | 32 | 11 | 19 | 0 | 0 |
| 20 ene | 32 | 0 | 12 | 18 | 0 |
| 22 feb | 32 | 0 | 0 | 7 | 23 |

1. En la fila 5, debajo de cada mes, suma el ingreso ganado: en C5 escribe `=SUMAPRODUCTO($B2:$B4;C2:C4)/30` (en una hoja en inglés, `=SUMPRODUCT($B2:$B4,C2:C4)/30`) y cópiala hasta F5.
2. En la fila 6 escribe la caja de cada mes, lo que Diego pagó: 35 en diciembre (la primera recarga dejó US$3 de vuelto en la billetera), 32 en enero, 32 en febrero y 0 en marzo.
3. Calcula lo que el operador le debe a Diego al cierre de febrero: todo lo cobrado menos todo lo ganado hasta febrero.

**Qué observar:** la caja es de US$35, US$32 y US$32, pero el ingreso ganado es US$11,73 en diciembre, US$33,07 en enero y US$26,67 en febrero. Febrero gana menos porque tiene tres días sin servicio, cuando Diego estaba en el portal de recarga. Al cierre de febrero, el operador cobró US$99 y ganó US$71,47: le debe US$27,53, que son US$24,53 en días de servicio (la columna de marzo) y US$3 de saldo en dinero. Si Diego nunca usara ese saldo, se convertiría en el *breakage* de la sección anterior.

Ahora míralo a escala de todo el operador: ¿qué pasaría si una parte de los cien mil clientes de Fibra Ejemplo fuera prepago?

> **Laboratorio interactivo: ¿Prepago o postpago?**
>
> Mueve la mezcla de clientes entre prepago y postpago y ajusta la mora, el incobrable, las bajas de cada modelo y los días que un cliente prepago tarda en recargar. Mira la caja de cada mes, cuánto se pierde por incobrable y por comisiones, cuánto queda en cuentas por cobrar y en ingreso diferido, y cuántos clientes quedan al cabo de un año.
>
> Cien mil clientes al empezar y sin ventas nuevas, para ver solo el efecto de cada modelo. Postpago a US$45 de promedio, prepago a US$32 por 30 días (con el impuesto incluido), comisión de recarga de 5 %. Todos los números son de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/bss/08-prepago-y-postpago.html#08-lab-2

> **Un caso real.** Un operador FTTH de la región lanzó un plan prepago para barrios donde muchos clientes no podían acreditar ingresos. En pocos meses ese segmento tenía la mora más baja del operador, porque no tenía mora: el que no recargaba quedaba en el portal. Pero el área de logística empezó a notar otra cosa: muchas líneas prepago se daban de baja después de dos o tres recargas y las ONT no volvían. Cada equipo perdido costaba más que varios meses de recarga. El operador ajustó tres cosas: un primer paquete un poco más caro que incluía parte del costo del equipo, avisos más insistentes antes de la baja y una visita de retiro agendada automáticamente el mismo día de la baja. La lección: en prepago el riesgo no desaparece, se muda del dinero al equipo.

## Quién decide el corte en prepago: el cobro en línea, sin pasar por cobranza

En el postpago, cortar es una decisión de negocio con muchas manos: la facturación emite, la cobranza espera, avisa, aplica su política (aviso el día −3, SMS el +1, WhatsApp el +7, suspensión parcial el +15) y recién entonces pide al OSS que suspenda. Marcos Ibáñez, del ciclo 1, pasa por esa escalera en el [capítulo 10](https://aaramirez.github.io/bss/10-cobranza.html). Hay tiempo para una llamada, un acuerdo de pago o una disputa.

En el prepago no hay nada de eso. No hay deuda que cobrar, así que la cobranza no participa. El que decide es el **cobro en línea** (*online charging*): el sistema que descuenta el saldo en el momento en que se usa o en que vence, y que corta cuando no queda, sin esperar al cierre de ningún ciclo. Su contrario es el **cobro fuera de línea** (*offline charging*), el de la mediación y la facturación, que cuenta el uso y lo cobra después. El [capítulo 6](https://aaramirez.github.io/bss/06-mediacion-y-tarificacion.html) explica los dos; aquí importa quién toma la decisión de cortar.

En las redes móviles, ese papel lo cumple el **OCS** (*Online Charging System*, sistema de cobro en línea), que en **5G** (la quinta generación de redes móviles) es la **CHF** (*Charging Function*, función de cobro): reserva saldo antes de cada llamada o sesión de datos y corta cuando no queda, como muestra el capítulo 6.

En la fibra de Fibra Ejemplo el cobro en línea es más simple, porque lo que se vende son días y no megas. El curso BNG muestra las dos formas de hacerlo en [Prepago y postpago vistos desde el BNG](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html):

- **Con una orden al vencer.** La billetera tiene un reloj por cliente. Cuando la vigencia de Diego termina, le avisa al OSS, y el servicio de órdenes del OSS cambia su ficha a `SUSPENDIDO` en el RADIUS y le manda al BNG un CoA que lo pasa al portal de recarga. El RADIUS no decide nada: guarda lo que la orden le dejó.
- **Con un tiempo de sesión.** Al abrir la sesión, el RADIUS le dice al BNG cuántos segundos le quedan a Diego, con el atributo `Session-Timeout`. Cuando se cumplen, el BNG cierra la sesión; la casa vuelve a entrar y el RADIUS, que ve en la ficha la vigencia vencida, la acepta solo con el perfil del portal. Así el corte ocurre aunque la billetera esté caída a esa hora.

En los dos casos la vuelta es igual: la recarga llega, la billetera pide la reconexión, el OSS deja la ficha en `PLAN-200` y su CoA devuelve la sesión a la normalidad en segundos, sin que Diego reinicie nada.

*Diagrama: **Quién decide el corte en cada modelo.** Dos flujos, uno sobre otro, con los mismos participantes a la derecha: el OSS, el RADIUS y el BNG. Arriba, el postpago de Marcos: la facturación emite (①), la cobranza espera el vencimiento y la gracia, manda los avisos (②) y el día +15 pide al OSS una orden de suspensión (③); el servicio de órdenes del OSS cambia la ficha en el RADIUS (④) y le manda el CoA al BNG (⑤). Quince días y varias áreas. Abajo, el prepago de Diego: la vigencia vence en la billetera (①), que le pide al OSS pasarlo al portal (②); el OSS cambia la ficha en el RADIUS (③) y le manda el CoA al BNG (④). Un segundo y ninguna persona. A la derecha de cada flujo, quién decide y cuándo.* ([ver el diagrama](https://aaramirez.github.io/bss/08-prepago-y-postpago.html#08-diagrama-5))

Por eso la billetera y el cobro en línea son sistemas de **tiempo real** (*real-time*): si se caen, nadie puede recargar ni volver, y se diseñan con más redundancia que la facturación, que corre de noche.

> **En la práctica.** Si trabajas en ventas, pregunta cómo cobra el cliente antes de ofrecer un plan: a quien tiene ingresos irregulares, el prepago le evita la mora y al operador, el incobrable. Si trabajas en atención, ante un cliente prepago sin servicio mira primero la vigencia: casi siempre es un vencimiento, no una avería. Si trabajas en finanzas, separa en los reportes la caja del ingreso, y vigila el ingreso diferido y el saldo que vence. Y si trabajas en sistemas, recuerda que la billetera no puede dormir de noche como la facturación: cada recarga es un cliente esperando frente al mostrador.

La idea que deja este capítulo es la del gimnasio: **el modelo de cobro decide quién asume el riesgo; en prepago el cliente paga antes, en postpago el operador presta**, y todos los sistemas, desde la billetera hasta la cobranza, se ordenan alrededor de esa decisión.

### Pruébate

- **¿Qué diferencia hay entre la cuenta de facturación de Carmen y la billetera de Diego?**
  Respuesta: La cuenta registra lo que Carmen debe y se salda con pagos contra facturas; la billetera registra lo que Diego tiene, en cubos de dinero y de días con su vencimiento, y se descuenta al usar o al comprar paquetes.
- **Diego recarga US$35 en el almacén. ¿Qué pasa en su billetera?**
  Respuesta: El cubo de dinero sube a US$35, el sistema compra 30 días de «Prepago 200» por US$32, el cubo de días se llena hasta dentro de 30 días a la misma hora y quedan US$3 de saldo en dinero.
- **¿Para qué sirve el identificador único de una recarga?**
  Respuesta: Para que un reintento del comercio o del agregador no se aplique dos veces: la billetera reconoce la recarga y responde que ya está aplicada (idempotencia). También permite revertirla y conciliarla.
- **¿Por qué en prepago no participa la cobranza en el corte?**
  Respuesta: Porque no hay deuda: cuando la vigencia vence o el saldo se acaba, el cobro en línea pasa al cliente al portal de recarga en el momento, sin avisos de mora ni días de gracia.
- **Diego compra 30 días por US$32 el 21 de diciembre. ¿Cuánto de ese paquete queda como ingreso diferido al cierre de diciembre?**
  Respuesta: Se ganaron 11 días (del 21 al 31), US$11,73; quedan diferidos 19 días, US$20,27.
- **¿Por qué un límite de consumo de voz lo aplica el cobro en línea y no la facturación?**
  Respuesta: Porque hay que bloquear la llamada en el momento en que pasaría el límite; la facturación trabaja al cierre del ciclo, cuando el gasto ya ocurrió.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice la regulación de tu país sobre el saldo prepago que vence sin usarse: se pierde, se devuelve o se conserva un plazo mínimo?
   Pista: busca el reglamento de usuarios de servicios de telecomunicaciones de tu regulador.
2. ¿Cómo trata la NIIF 15 el *breakage*, el dinero cobrado que el cliente probablemente nunca usará?
   Pista: busca «IFRS 15 breakage customer's unexercised rights».
3. ¿Cómo funcionaban las tarjetas de recarga con PIN (los cupones raspables) y por qué casi desaparecieron frente a la recarga electrónica?
   Pista: busca «voucher recarga prepago PIN historia».
4. ¿Qué es un corresponsal bancario y por qué en muchos países de la región es uno de los canales más usados para pagar servicios?
   Pista: busca «corresponsales bancarios inclusión financiera».
5. ¿Qué es la norma PCI DSS y por qué la app de un operador casi nunca guarda el número completo de la tarjeta?
   Pista: busca «PCI DSS tokenización de tarjetas».

### Para saber más

- [Corte y reconexión, capítulo 44 de Cómo funciona un telco](https://aaramirez.github.io/telco/44-corte-y-reconexion.html) · lectura
- [Cambiar en caliente: CoA, portal de pago y prepago, en el curso BNG](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html) · curso
- [TMF654 Prepay Balance Management: especificación pública en GitHub (inglés)](https://github.com/tmforum-apis/TMF654_PrepayBalanceManagement) · referencia
- [RFC 8506: Diameter Credit-Control Application (inglés)](https://www.rfc-editor.org/rfc/rfc8506) · norma
- [Online charging system (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Online_charging_system) · lectura
- [NIIF 15, ingresos de contratos con clientes (IFRS Foundation, inglés)](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-15-revenue-from-contracts-with-customers/) · norma
