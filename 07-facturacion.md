---
titulo: "La facturación: ciclos, prorrateos y la factura que se entiende"
curso: "BSS: los sistemas del negocio del operador"
posicion: "Capítulo 07 de 13"
url: https://aaramirez.github.io/bss/07-facturacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La facturación: ciclos, prorrateos y la factura que se entiende

*Cada semana, Fibra Ejemplo emite unas veinticinco mil facturas en una sola noche. Este capítulo abre esa noche: cómo se reparten los clientes en ciclos, por qué se cobra por adelantado o por mes vencido, cómo se calcula un cambio de plan a mitad de mes y por qué una factura se prueba antes de salir.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/07-facturacion.html.

El 8 de diciembre, a las siete de la mañana, Carmen Díaz recibe un correo de Fibra Ejemplo: «Tu factura FAC-0104821 ya está disponible. Total: US$42,90. Vence el 23 de diciembre». Carmen frunce el ceño. Hace cinco días compró por la web «Hogar 500 + Voz» con la promoción de diciembre, y la página decía bien grande «US$39 los tres primeros meses». ¿De dónde salen los otros US$3,90?

Esa noche, el sistema de facturación armó su factura y otras veinticinco mil más, las de todo el ciclo del día 8. Si una sola regla estaba mal, el error se repitió miles de veces antes del amanecer. Este capítulo abre esa noche: al final vas a poder explicarle a Carmen cada centavo y vas a entender por qué el ciclo se prueba antes de emitir.

> **Imagínalo así.** Piensa en el administrador de un edificio de departamentos que cobra los gastos comunes. No le cobra a los cien departamentos el mismo día: reparte la tarea en cuatro tandas para no pasarse una noche entera haciendo cuentas. A cada departamento le cobra el mes que empieza (la limpieza y el portero ya están contratados), pero el agua caliente la cobra por lo que marcó el medidor el mes que terminó. Si alguien se mudó el día 20, le cobra solo los días que vivió ahí. Y antes de meter las cuentas debajo de cada puerta, revisa a mano unas cuantas, porque sabe que si se equivocó en la fórmula, se equivocó en las cien.

## Ciclos de facturación y fechas de corte: por qué no todos facturan el mismo día

La **facturación** (*billing*) es el sistema que junta todo lo que corresponde cobrarle a una cuenta en un período y lo convierte en una **factura** (*invoice* o *bill*): el documento que dice cuánto se debe, por qué y hasta cuándo se puede pagar. La pieza que la ordena en el tiempo es el **ciclo de facturación** (*billing cycle*), el período que cubre cada factura, y su **fecha de corte** (*cut-off date*), el día en que el ciclo se cierra y se arma la factura.

Fibra Ejemplo tiene unos cien mil clientes repartidos en cuatro ciclos, con corte los días **1, 8, 15 y 22** de cada mes. Cada ciclo tiene unos veinticinco mil clientes, y la factura **vence 15 días después del corte**. En un mes de 31 días, la del ciclo 1 vence el 16; la del 8, el 23; la del 15, el 30, y la del 22, el 6 del mes siguiente. En los meses más cortos, las dos últimas se corren hasta tres días.

¿Por qué no facturar a todos el día 1? Por cuatro áreas a la vez:

- **Sistemas.** Cien mil facturas en una noche exigen cuatro veces más capacidad que veinticinco mil.
- **Atención.** Las preguntas sobre la factura llegan en los días que siguen a la emisión; con cuatro ciclos se reparten a lo largo del mes.
- **Finanzas.** El dinero entra en cuatro oleadas, y la caja no pasa tres semanas vacía.
- **Cobranza.** Los avisos, las suspensiones y las reconexiones también se reparten.

A cada cliente se le asigna un ciclo en el alta. Hay operadores que lo dejan elegir («quiero pagar después de cobrar mi sueldo»); Fibra Ejemplo le asigna **el ciclo cuyo corte llega primero después de la activación**. El servicio de Carmen se activó el viernes 5 de diciembre a las 11:05, y el corte más próximo era el del día 8: Carmen quedó en el ciclo 8, con vencimiento el día 23. Su vecina Elena Paredes, la primera clienta del barrio, y su vecino Marcos Ibáñez están en el del 1.

*Diagrama: **Los cuatro ciclos de Fibra Ejemplo en un mes.** Una regla con los días del 1 al 31 y, debajo, una fila por ciclo. En cada fila, el triángulo marca el corte (el día en que se arma la factura) y el círculo, el vencimiento quince días después. El ciclo 8, resaltado, es el de Carmen. A la derecha, los clientes de cada ciclo y un vecino de ejemplo; abajo, la carga de trabajo: cuatro noches chicas en lugar de una grande.* ([ver el diagrama](https://aaramirez.github.io/bss/07-facturacion.html#07-diagrama-1))

Una advertencia de vocabulario: «corte» se usa para dos cosas. La **fecha de corte** es el cierre del ciclo. El **corte del servicio**, o corte total, es dejar al cliente sin servicio por falta de pago, el último paso de la cobranza, que antes pasa por la suspensión parcial (capítulo 10). En este curso siempre se dice cuál de los dos es.

## Cobrar por adelantado o por mes vencido

¿La factura del 8 de diciembre cobra el mes que empieza o el que terminó? Depende del cargo.

- **Por adelantado** (*in advance*): la factura cobra el período que empieza. Es lo normal para los **cargos recurrentes** (*recurring charges*), los que se repiten cada mes por el mismo monto, como el plan o la IP fija.
- **Por mes vencido** (*in arrears*): la factura cobra el período que terminó. Es lo único posible para los **cargos por uso** (*usage charges*), como las llamadas, porque nadie sabe cuántos minutos va a hablar el cliente hasta que habla. Los registros llegan de la mediación ya valorados, como mostró el [capítulo 6](https://aaramirez.github.io/bss/06-mediacion-y-tarificacion.html).

Fibra Ejemplo hace las dos cosas a la vez: **los cargos fijos, por adelantado; la voz, por mes vencido**. Por eso la factura del 8 de enero de Carmen, la FAC-0204821, cobra el plan del 8 de enero al 7 de febrero y las llamadas a celulares y de larga distancia del 8 de diciembre al 7 de enero. Cada línea de la factura tiene que decir qué período cubre; si no, el cliente cree que le están cobrando dos meses.

Los **cargos únicos** (*one-time charges*), como la instalación o una **ONT** (*Optical Network Terminal*, terminal de red óptica: el equipo de fibra que queda en la casa) no devuelta, se cobran en la primera factura que sale después del hecho que los origina.

*Diagrama: **Una factura, dos relojes.** Arriba, los cortes del ciclo 8. La factura del 8 de enero mira hacia adelante para los cargos fijos (del 8 de enero al 7 de febrero) y hacia atrás para las llamadas (del 8 de diciembre al 7 de enero). A la derecha, el resultado, la factura FAC-0204821: el plan con la promoción (US$39), 22 minutos a celulares (US$1,10) y 15 de larga distancia nacional (US$0,45): US$40,55, con el impuesto de ejemplo incluido (US$5,29).* ([ver el diagrama](https://aaramirez.github.io/bss/07-facturacion.html#07-diagrama-2))

Cobrar por adelantado tiene una consecuencia: cuando algo cambia a mitad del período, parte de lo cobrado no corresponde y hay que ajustarlo. Ese ajuste es el prorrateo.

## Prorrateo en altas, cambios de plan y bajas

El **prorrateo** (*proration*) cobra cada cosa solo por los días que el cliente la tuvo. La cuenta es siempre la misma:

> importe = precio mensual × días con el servicio ÷ días del período

Lo que cambia de un operador a otro son tres reglas, que viven en el catálogo (capítulo 4) y no en el código:

- **¿Días reales o mes comercial?** Fibra Ejemplo divide por los días reales del período (28, 29, 30 o 31). Otros dividen siempre por 30, el **mes comercial** (*30-day month*): más fácil de explicar, pero en un período de 31 días cobra un día de más.
- **¿El día del cambio cuenta con el plan viejo o con el nuevo?** En Fibra Ejemplo, el día del cambio ya se cobra con el plan nuevo.
- **¿Se prorratea siempre?** Muchos operadores prorratean las subidas en el acto y dejan las bajadas para el ciclo siguiente, para no devolver dinero. El capítulo 43 de «Cómo funciona un telco», [Cambio de plan](https://aaramirez.github.io/telco/43-cambio-de-plan.html), cuenta esa decisión con una hoja de cálculo para armarlo.

### El alta: los primeros días de Carmen

Carmen se activó el 5 de diciembre y su primer corte fue el 8. Los días 5, 6 y 7 son los últimos del período anterior (del 8 de noviembre al 7 de diciembre, 30 días). La primera factura cobra esos tres días prorrateados y, por adelantado, el mes que empieza:

- «Hogar 500 + Voz», 3 de 30 días: 52 × 3 ÷ 30 = **US$5,20**.
- «Hogar 500 + Voz» del 8 de diciembre al 7 de enero: **US$52,00**.
- La promoción web, 25 % de descuento sobre los cargos fijos de las tres primeras facturas: 25 % de 57,20 = **−US$14,30**.
- La instalación, US$40, y una bonificación de −US$40 por comprar en la web.

Por eso Carmen ve US$42,90, y no US$39: también le cobran, con descuento, tres días que ya usó (5,20 menos el 25 %: 3,90). Desde enero no habrá días sueltos.

### El cambio de plan: Elena sube a 500 el día 15

Elena, del ciclo 1, tiene «Hogar 200» (`PLAN-200`, US$30). Su factura del 1 de noviembre ya le cobró por adelantado el período del 1 al 30 de noviembre (30 días). El domingo 15 de noviembre a las 20:30 sube a «Hogar 500» (`PLAN-500`, US$45): el pedido `PC-51455` genera la orden `OS-80455`. En la red, el cambio es un **CoA** (*Change of Authorization*, cambio de autorización) que el servicio de órdenes del **OSS** (*Operations Support Systems*, los sistemas que operan la red) le manda al **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que controla la navegación de cada cliente. Esa noche el BNG lo rechazó con un **NAK** (*negative acknowledgement*, respuesta negativa) y la orden lo resolvió con un **Disconnect** (desconexión): la sesión se cerró y volvió en segundos con el plan nuevo, como cuenta el curso [Automatizar el BNG](https://aaramirez.github.io/automatizacion-del-bng/07-coa-desde-el-codigo.html). Al BSS solo le importa la fecha del cambio.

Del 15 al 30 de noviembre hay 16 días, contando el del cambio. La factura del 1 de diciembre tiene dos líneas que vienen del cambio y una que es el mes nuevo:

| Línea | Cuenta | Importe |
|---|---|---|
| Crédito de «Hogar 200», del 15 al 30 de noviembre | 30 × 16 ÷ 30 | −16,00 |
| Cargo de «Hogar 500», del 15 al 30 de noviembre | 45 × 16 ÷ 30 | 24,00 |
| «Hogar 500», del 1 al 31 de diciembre | mes completo | 45,00 |
| **Total** (incluye 6,91 de impuesto) |  | **53,00** |

Elena esperaba US$45 y le llegan US$53. La diferencia es justa, pero solo se entiende si la factura muestra las dos líneas del ajuste con sus fechas; una sola que diga «ajuste: 8,00» es una llamada segura.

*Diagrama: **El prorrateo del cambio de plan de Elena.** Arriba, noviembre como una barra de 30 días. Del 1 al 14, en gris claro, el plan de 200; desde el 15, el plan de 500, con una marca en el domingo 15 a las 20:30, cuando entró el cambio. Debajo, cómo lo cobra la factura del 1 de diciembre: el crédito de 16 días del plan viejo (−16,00), el cargo de 16 días del plan nuevo (+24,00) y, debajo, diciembre completo por adelantado (45,00). La suma de las tres es el total: 53,00, con el impuesto incluido.* ([ver el diagrama](https://aaramirez.github.io/bss/07-facturacion.html#07-diagrama-3))

> **Laboratorio interactivo: Prorrateo**
>
> Elena sube de plan el día 15 de su ciclo. Mueve el día del cambio, elige el plan de origen y el de destino, el largo del período, si se divide por los días reales o por un mes comercial de 30 días, y si se cobra por adelantado o por mes vencido. Mira cada línea de su próxima factura, el total con el impuesto desglosado y cuánto cambia frente a no prorratear.
>
> El ciclo de Elena corta el día 1. El día del cambio ya se cobra con el plan nuevo. Precios de ejemplo con el impuesto de ejemplo del 15 % incluido: la factura lo desglosa como total − total ÷ 1,15.
>
> Se usa en la página: https://aaramirez.github.io/bss/07-facturacion.html#07-lab-1

### La baja: la última factura

Al final del curso Carmen se da de baja, ya en Los Pinos y con la permanencia cumplida. Supón que la baja queda efectiva el día 20 de un período de 30 días que empezó el 8. Su **factura final** (*final bill*) devuelve los 18 días pagados que no usará (52 × 18 ÷ 30 = −US$31,20) y cobra la voz pendiente, digamos US$1,00: −US$30,20, un **saldo a favor** (*credit balance*) que el operador le devuelve.

Dos cargos pueden darle vuelta al signo. Si Carmen no devuelve la ONT, que recibió en **comodato** (*loan for use*, préstamo de un bien que sigue siendo del operador), se le cobran US$60. Y si se hubiera ido antes de cumplir los 12 meses de **permanencia** (*minimum term*), pagaría la parte proporcional de la instalación que le regalaron: US$40 × meses que faltan ÷ 12. En el mes 9, serían US$10. Por eso la primera factura muestra la instalación como cargo y bonificación: el día de la baja, ese valor tiene que estar a la vista.

## Impuestos y factura electrónica, en términos generales

**Los impuestos.** Los precios de Fibra Ejemplo se anuncian con el impuesto incluido, como exige la ley en muchos países de la región: «Hogar 500 + Voz» cuesta US$52 y eso paga el cliente. En este curso se usa un **impuesto de ejemplo del 15 %**. La factura igual tiene que **desglosarlo**, decir cuánto del total es impuesto, y la cuenta va al revés de la que se aprende en la escuela: no se suma el 15 % al precio, se separa del total. El valor sin impuesto es total ÷ 1,15, y el impuesto, total − total ÷ 1,15. En la primera factura de Carmen: 42,90 ÷ 1,15 = 37,30 sin impuesto y 5,60 de impuesto. Sacar el 15 % del total (6,44) es un error clásico: supone que el precio no lo incluía.

En la vida real puede haber un impuesto al valor agregado, tasas propias de las telecomunicaciones, contribuciones a fondos de servicio universal y tasas municipales, que dependen de la dirección del servicio, del tipo de cliente y del producto, y que cambian por país. Por eso la facturación le pregunta a un **motor de impuestos** (*tax engine*), un servicio que conoce las reglas vigentes y devuelve, línea por línea, qué impuestos aplican.

**El redondeo.** ¿El impuesto se desglosa línea por línea o sobre el total? Los dos caminos pueden diferir en un centavo, y un centavo en veinticinco mil facturas son US$250 por ciclo. La regla se elige una vez y se aplica igual en todas.

**La factura electrónica.** En muchos países de la región la factura es un archivo estructurado, normalmente **XML** (*Extensible Markup Language*, lenguaje de marcado extensible), que el operador firma digitalmente y envía a la autoridad tributaria, directamente o por medio de un proveedor autorizado. La autoridad lo valida (que el emisor exista, que la numeración sea correcta, que los impuestos cuadren) y le asigna un código único. Recién entonces vale como documento fiscal y llega al cliente, con su versión legible en **PDF** (*Portable Document Format*, formato de documento portátil). Cada país le pone su nombre: en México es el **CFDI** (*Comprobante Fiscal Digital por Internet*), que timbra un proveedor autorizado; en Chile, el **DTE** (*Documento Tributario Electrónico*) del Servicio de Impuestos Internos; en Colombia, la factura electrónica de venta con su **CUFE** (*Código Único de Factura Electrónica*) ante la DIAN (Dirección de Impuestos y Aduanas Nacionales), su autoridad tributaria.

Para el ciclo, eso tiene dos consecuencias: la autoridad puede rechazar algunas facturas (una dirección sin código de municipio), que no salen hasta corregirse; y **una factura validada ya no se puede editar**. Si tiene un error, se emite otro documento que la corrige.

## Ajustes, notas de crédito y disputas

Hay tres herramientas para corregir, de la más liviana a la más formal.

**El ajuste** (*adjustment*) es un cargo o un crédito que se agrega a la cuenta y aparece en la factura siguiente. Sirve para lo que todavía no se facturó o para compensaciones: tres días de servicio caído que el área técnica confirmó con un ticket del **NMS** (*Network Management System*, sistema de gestión de la red), un cargo de reconexión que no correspondía, una cortesía que atención ofreció para retener a un cliente. Cada ajuste lleva un motivo de una lista cerrada, quién lo autorizó y un límite por rol; sin esas reglas, se vuelve una de las fugas del capítulo 11.

**La nota de crédito** (*credit note*) es el documento fiscal que corrige una factura ya emitida. Hace referencia a la factura original, dice qué parte se anula y por qué, y pasa por la misma validación electrónica que la factura. Si el error fue cobrar de menos, el camino inverso es una **nota de débito** (*debit note*). La **API** (*Application Programming Interface*, interfaz de programación) de facturas de TM Forum, la asociación de la industria, la **TMF678** (*Customer Bill Management*, gestión de facturas del cliente), trata la nota de crédito como una categoría más de factura, junto a la normal, el duplicado y la factura final.

**La disputa** (*dispute*) es el reclamo formal del cliente sobre un monto. Lo importante no es solo resolverla, sino lo que pasa mientras tanto: el monto en disputa queda **retenido** (*on hold*) y la cobranza no puede suspender al cliente por esa parte. El resto de la factura sigue su curso normal. Si la disputa se resuelve a favor del cliente, sale una nota de crédito; si no, el monto vuelve a estar exigible, con una explicación.

*Diagrama: **Una disputa, de la llamada a la nota de crédito.** Cinco participantes: el cliente, atención (con el **CRM**, *Customer Relationship Management*, el sistema de gestión de clientes), la facturación, la cobranza y la autoridad tributaria; el tiempo corre hacia abajo. En el reclamo (① y ②) el cliente dice que le cobraron dos veces las mismas llamadas y la agente abre una disputa con el monto y el motivo. En la retención (③) la facturación retiene ese monto y la cobranza deja de contarlo. En la revisión (④) se confirma el duplicado con la mediación. En la corrección (⑤ a ⑦) sale una nota de crédito que cita la factura original, la autoridad la valida y el cliente recibe su saldo nuevo. A la derecha, cuánto tarda cada fase.* ([ver el diagrama](https://aaramirez.github.io/bss/07-facturacion.html#07-diagrama-4))

En el ejemplo de la figura, un archivo de la central de voz se cargó dos veces. Si al revisar se descubre que afectó a otros 2.000 clientes, ya no es una disputa: es un incidente, y conviene emitir las notas de crédito a todos antes de que llamen.

## Correr un ciclo: volúmenes, pruebas y la factura de muestra antes de emitir

Correr un ciclo, lo que en la jerga se llama el **bill run** (corrida de facturación), es un proceso de una noche con pasos fijos. En Fibra Ejemplo, el ciclo 8 de diciembre se ve así:

1. **Cierre** (00:00 del día 8). Se congela el ciclo: lo que llegue después queda para el ciclo siguiente.
2. **Espera del uso** (hasta las 02:00). Llegan los últimos archivos de la mediación; uno que llega tarde se cobra un mes después.
3. **Cálculo** (02:00 a 04:00). Para cada cuenta, el sistema lee precios del catálogo, productos y dirección del CRM y uso valorado de la tarificación; aplica prorrateos, promociones y ajustes, y pide los impuestos.
4. **Controles automáticos** (04:00). Reglas sobre todo el lote: totales frente al ciclo anterior, facturas en cero o negativas, saltos grandes, promociones vencidas.
5. **Factura de muestra** (04:30 a 06:00). El equipo revisa a mano una factura de cada plan, de cada promoción activa, de cada tipo de cambio del mes y las que los controles marcaron, tal como las verá el cliente.
6. **Aprobación**. Si la muestra está bien, el responsable aprueba; si no, se detiene, se corrige y se recalcula lo afectado.
7. **Emisión fiscal y envío** (06:00 a 07:00). Cada factura se firma, se valida ante la autoridad y se envía por correo o por la app.
8. **Contabilidad**. El total del ciclo pasa a **cuentas por cobrar** (*accounts receivable*) en el sistema contable, el **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales), que el curso [Sistemas ERP](https://aaramirez.github.io/sistemas-erp/temario.html) explica a fondo.

*Diagrama: **Una noche de ciclo, mensaje por mensaje.** Seis participantes: la mediación, el catálogo y el CRM, la facturación, el equipo de revisión, la autoridad tributaria y el ERP; el tiempo corre hacia abajo. Las facturas pasan por los estados «nueva» (④), «retenida» mientras se revisa la muestra (⑤ y ⑥), «validada» ante la autoridad (⑦ y ⑧) y «enviada»; al final, el total pasa al ERP (⑨). A la derecha, la hora aproximada de cada fase.* ([ver el diagrama](https://aaramirez.github.io/bss/07-facturacion.html#07-diagrama-5))

Los nombres de los estados no son inventados. La API TMF678 define para cada factura los estados `new` (nueva), `onHold` (retenida), `validated` (validada), `sent` (enviada), `partiallyPaid` (pagada en parte) y `settled` (saldada), y distingue una factura de ciclo (`onCycle`) de una fuera de ciclo (`offCycle`), como la factura final de una baja.

### Práctica (en la terminal): Lee la factura según TM Forum

Vas a descargar la especificación pública de la API TMF678 desde el repositorio de TM Forum en GitHub y listar los campos de una factura y sus estados. Solo lee un archivo de texto; no se conecta a ningún sistema.

```
# Windows (PowerShell)
$u = 'https://raw.githubusercontent.com/tmforum-apis/TMF678_CustomerBill/main/TMF678-CustomerBill-v4.0.0.swagger.json'
(Invoke-RestMethod $u).definitions.CustomerBill.properties.PSObject.Properties.Name
(Invoke-RestMethod $u).definitions.stateValue.enum
(Invoke-RestMethod $u).definitions.CustomerBill.properties.runType.description

# macOS y Linux
curl -s https://raw.githubusercontent.com/tmforum-apis/TMF678_CustomerBill/main/TMF678-CustomerBill-v4.0.0.swagger.json -o tmf678.json
python3 -c "import json; d=json.load(open('tmf678.json')); print('\n'.join(d['definitions']['CustomerBill']['properties']))"
python3 -c "import json; d=json.load(open('tmf678.json')); print(d['definitions']['stateValue']['enum'])"
python3 -c "import json; d=json.load(open('tmf678.json')); print(d['definitions']['CustomerBill']['properties']['runType']['description'])"
```

1. En la lista de campos, busca los que corresponden a la factura de Carmen: el número (`billNo`), la fecha (`billDate`), el período que cubre (`billingPeriod`), el vencimiento (`paymentDueDate`), el total con y sin impuestos (`taxIncludedAmount`, `taxExcludedAmount`) y lo que falta pagar (`remainingAmount`).
2. Mira la lista de estados y ordénala como la vive la factura de Carmen, del cálculo al pago.
3. Lee la descripción de `runType`. Si usaste macOS o Linux, borra `tmf678.json` al terminar.

**Qué observar:** la factura no guarda las líneas dentro de sí: cada cargo es un `AppliedCustomerBillingRate` aparte, con su propio `periodCoverage` (el período que cubre), y así se puede mostrar que el plan va por adelantado y la voz por mes vencido. Hay un estado `onHold` antes de `validated`: la API deja lugar para la revisión de la muestra. Y `runType` separa la factura de ciclo de la que sale por otro motivo, como una baja.

### Por qué la muestra es obligatoria

Un error en una regla se repite en todas las facturas a las que aplica, y corregir después de emitir cuesta mucho más que revisar antes: notas de crédito, llamadas, reenvíos y, si se cobró de menos, decidir si la diferencia se cobra o se pierde.

Los controles y la muestra se complementan. Un error frecuente aparece en casi cualquier muestra al azar; uno raro (cincuenta facturas de veinticinco mil) casi nunca, y para eso están las reglas sobre todo el lote. Pruébalo con un ciclo lleno de trampas.

> **Laboratorio interactivo: Corre el ciclo**
>
> El ciclo 8 trae errores escondidos. Elige qué controles automáticos corren y de qué tamaño es la muestra que revisa el equipo, y corre el ciclo. Mira qué errores aparecen en la muestra y cuáles se escapan. Después decide si emites o detienes el ciclo, y mira cuántas facturas salieron mal, cuántas llamadas se esperan y cuánto cuesta corregir frente a cuánto cuesta esperar un día.
>
> Unas 25.000 facturas, con un promedio de US$45 cada una, impuesto incluido. Los errores, sus cantidades y los costos (US$4 por factura corregida, entre nota de crédito y atención) son de ejemplo. La muestra se elige al azar: córrela varias veces.
>
> Se usa en la página: https://aaramirez.github.io/bss/07-facturacion.html#07-lab-2

> **Un caso real.** Un operador FTTH de la región subió el precio de uno de sus planes y lo cargó en el catálogo con la fecha de inicio equivocada: un mes antes de lo anunciado. El ciclo corrió de noche sin muestra a mano, porque «era un ciclo normal», y miles de clientes recibieron una factura con el precio nuevo un mes antes de tiempo. El centro de llamadas se llenó en dos horas y el operador tuvo que emitir notas de crédito a todos los afectados. Desde entonces, cualquier ciclo que incluya un cambio de precio o de promoción lleva una muestra obligatoria de cada plan tocado, y el cambio en el catálogo lo revisa una segunda persona antes de su fecha de inicio.

## Una factura que se entiende: diseño y los reclamos más comunes

Una factura tiene dos lectores: el cliente y la autoridad tributaria. Las que generan menos llamadas ponen al cliente primero:

- **Arriba, la respuesta**: el total, la fecha de vencimiento y cómo pagar en un toque (un código **QR**, *Quick Response*, que se lee con la cámara del celular, un enlace a la app o el número de cliente como referencia).
- **Después, por qué cambió**: si el total es distinto al del mes anterior, una frase que lo explique. «Este mes pagas más porque incluye 3 días de diciembre» o «tu promoción terminó el 7 de marzo».
- **Luego, el detalle**: cada línea con su período, agrupada en cargos fijos, uso, cargos únicos, descuentos e impuestos.
- **Al final, lo fiscal**: el código de validación, los datos del emisor y lo que la ley exija.

*Diagrama: **La primera factura de Carmen, anotada.** A la izquierda, la factura FAC-0104821 del 8 de diciembre como la ve Carmen en la app: arriba el total (US$42,90) y el vencimiento (23 de diciembre); en el medio, cada línea con su período y el impuesto incluido; abajo, el desglose: el valor sin impuesto (37,30), el impuesto de ejemplo (5,60) y el código fiscal. A la derecha, globos naranjas con las tres preguntas que más genera una primera factura; un círculo con el mismo número marca, junto al detalle, la línea que responde cada una.* ([ver el diagrama](https://aaramirez.github.io/bss/07-facturacion.html#07-diagrama-6))

Los reclamos se repiten en casi todos los operadores, y la factura puede adelantarse a ellos:

| Reclamo | De dónde sale | Qué ayuda |
|---|---|---|
| «La primera factura es más cara de lo que me dijeron» | Días prorrateados del alta | Una línea con fechas y una frase arriba que lo diga |
| «Este mes subió sin aviso» | Terminó la promoción | Avisar en la factura anterior: «tu promoción termina el 7 de marzo» |
| «Me cobraron dos planes» | Prorrateo de un cambio de plan | Devolución y cargo en líneas separadas, con fechas |
| «No hice esas llamadas» | Uso real a celulares o, a veces, uso duplicado | El detalle de llamadas en la app, con fecha, hora y número |
| «Pagué y me sigue apareciendo la deuda» | Un pago que no se aplicó a tiempo | Mostrar los pagos recibidos; es tema del capítulo 9 |
| «¿Qué es este impuesto?» | Impuestos y tasas con nombres técnicos | Un nombre claro y un enlace que lo explique |

> **En la práctica.** El martes 9 de diciembre a las 10:15 Carmen llama. La atiende Lucía, agente de la cola de Fibra Ejemplo en Contacto Uno, el centro de contacto tercerizado. Lucía abre la vista 360 del CRM, ve la factura FAC-0104821 con sus líneas y no necesita abrir un reclamo: «Su plan con la promoción cuesta US$39 por mes, más las llamadas, en enero y en febrero. Esta primera factura incluye además los tres días que usó antes de su fecha de corte, del 5 al 7 de diciembre, que con el descuento son US$3,90. El impuesto ya está incluido en los precios: la factura solo muestra cuánto es. La instalación aparece cobrada y bonificada: no la paga». La llamada dura cuatro minutos. Con una frase arriba («incluye 3 días de diciembre»), Carmen no habría llamado. El capítulo 3 muestra la vista 360 y el curso [Cómo funciona un call center](https://aaramirez.github.io/call-center/) cuenta cómo se atiende una llamada así.

La facturación es la pieza del BSS donde los errores son más caros y visibles, porque llegan al bolsillo del cliente con su nombre impreso. Por eso la idea que guía la noche del ciclo es simple: **el ciclo se prueba antes de emitir, porque corregir una factura cuesta mucho más que revisarla**.

### Pruébate

- **¿Por qué Fibra Ejemplo reparte a sus clientes en cuatro ciclos en lugar de facturar a todos el día 1?**
  Respuesta: Para repartir la carga de los sistemas, las llamadas de atención, la entrada de dinero y el trabajo de cobranza a lo largo del mes, en lugar de concentrarlos en una sola fecha.
- **¿Qué cobra por adelantado y qué por mes vencido la factura del 8 de enero de Carmen?**
  Respuesta: Por adelantado, los cargos fijos (el plan y la línea de voz) del 8 de enero al 7 de febrero; por mes vencido, las llamadas a celulares y de larga distancia del 8 de diciembre al 7 de enero.
- **Si Elena hubiera subido de «Hogar 200» a «Hogar 500» el 20 de noviembre, ¿cuánto sería el ajuste, si el día del cambio ya cuenta con el plan nuevo?**
  Respuesta: Del 20 al 30 de noviembre hay 11 días. Crédito: 30 × 11 ÷ 30 = −11,00. Cargo: 45 × 11 ÷ 30 = 16,50. Ajuste: 5,50 a cobrar, con el impuesto incluido.
- **¿Cuánto impuesto incluye la factura FAC-0204821 de US$40,55?**
  Respuesta: 40,55 − 40,55 ÷ 1,15 = 40,55 − 35,26 = US$5,29.
- **¿Por qué no se puede corregir una factura electrónica ya validada, y qué se hace en su lugar?**
  Respuesta: Porque ya es un documento fiscal registrado ante la autoridad. Se emite una nota de crédito (o de débito) que hace referencia a la original y corrige la diferencia.
- **¿Qué pasa con la cobranza mientras un cliente tiene una disputa abierta?**
  Respuesta: El monto en disputa queda retenido y no cuenta como deuda para suspender; el resto de la factura sigue su curso normal.
- **¿Por qué una muestra al azar no alcanza para revisar un ciclo?**
  Respuesta: Porque los errores raros, que afectan a pocas facturas, casi nunca aparecen en una muestra chica. Hacen falta además controles automáticos sobre todo el lote: facturas en cero, saltos grandes, promociones vencidas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el redondeo «al par» o redondeo bancario, y en qué se diferencia del redondeo que se aprende en la escuela?
   Pista: busca «redondeo bancario round half to even».
2. ¿Por qué las autoridades tributarias exigen que las facturas tengan una numeración consecutiva sin saltos?
   Pista: busca «folio consecutivo factura control tributario».
3. ¿Qué es una firma electrónica con certificado digital y cómo comprueba quien recibe un XML que no fue alterado?
   Pista: busca «firma XAdES factura electrónica».
4. ¿Qué plazo tiene un cliente de telecomunicaciones en tu país para reclamar una factura, y qué organismo resuelve si el operador no le da la razón?
   Pista: busca el regulador de telecomunicaciones o la oficina de defensa del consumidor de tu país.
5. ¿Qué es el formato PDF/A y por qué se usa para archivar documentos durante muchos años?
   Pista: busca «PDF/A ISO 19005».

### Para saber más

- [BSS: del producto a la factura, capítulo 34 de Cómo funciona un telco](https://aaramirez.github.io/telco/34-bss.html) · lectura
- [Cambio de plan, capítulo 43 de Cómo funciona un telco](https://aaramirez.github.io/telco/43-cambio-de-plan.html) · lectura
- [TMF678 Customer Bill Management: especificación pública en GitHub (inglés)](https://github.com/tmforum-apis/TMF678_CustomerBill) · referencia
- [Telecommunications billing (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Telecommunications_billing) · lectura
- [Factura electrónica (Wikipedia)](https://es.wikipedia.org/wiki/Factura_electr%C3%B3nica) · lectura
