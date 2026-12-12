---
titulo: "Del botón «Contratar» al dinero en el banco: qué es el BSS"
curso: "BSS: los sistemas del negocio del operador"
posicion: "Capítulo 01 de 13"
url: https://aaramirez.github.io/bss/01-que-es-el-bss.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Del botón «Contratar» al dinero en el banco: qué es el BSS

*Entre el clic en «Contratar» y el dinero en la cuenta del operador hay ocho sistemas que se pasan la posta. Este capítulo los presenta con una analogía de tienda, marca dónde termina el negocio y empieza la red, y presenta a la clienta que recorre todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/01-que-es-el-bss.html.

Un miércoles a las ocho de la noche, Carmen Díaz entra desde el sofá a la web de Fibra Ejemplo, escribe su dirección en el barrio Las Acacias, elige «Hogar 500 + Voz» y aprieta «Contratar». El plan cuesta US$52 al mes, pero la promoción web de diciembre se lo deja en US$39 los tres primeros meses, y la instalación le sale gratis. La página contesta en dos segundos: «¡Listo! Te visitaremos el viernes entre las 9 y las 12». Para Carmen, el trámite duró cuatro minutos.

Para el operador, recién empieza. En los próximos meses alguien tiene que comprobar que Carmen es quien dice ser, recordar qué plan eligió y a qué precio, pedirle a la red que la conecte, contar las llamadas que haga, armarle una factura que se entienda, cobrarle, aplicar el pago a la factura correcta, avisarle si se atrasa y, si un día no paga, decidir qué hacer. Y al final alguien tiene que revisar que todo lo que la red le entregó se le haya cobrado.

Ninguna persona hace todo eso a mano: lo hacen los **sistemas de soporte al negocio**, que la industria llama **BSS** (*Business Support Systems*). Este curso los abre uno por uno. Este primer capítulo dibuja el mapa: qué piezas hay, dónde termina el BSS y empieza la red, quién usa cada pieza y quiénes nos acompañarán en el camino.

*Diagrama: **Dónde estamos.** Cinco franjas, de arriba abajo. Arriba, los canales por donde llega el cliente: la web, la app, la tienda, el centro de llamadas y los agentes de pago. Debajo, la franja de los sistemas del negocio, en color tierra: las ocho piezas del BSS, de la ficha del cliente al aseguramiento de ingresos, cada una con el capítulo que la abre. Más abajo, la integración que traduce las órdenes comerciales en trabajo técnico, y la franja azul de la operación, con el **OSS** (*Operations Support Systems*, sistemas de soporte a la operación), que opera la red, y el **NMS** (*Network Management System*, sistema de gestión de red), que la vigila. Abajo del todo, la red: la **OLT** (*Optical Line Terminal*, terminal de línea óptica), el equipo de la central que atiende a un barrio; el **BNG** (*Broadband Network Gateway*, pasarela de red de banda ancha), la puerta por la que cada casa sale a Internet, y la **ONT** (*Optical Network Terminal*, terminal de red óptica), la caja donde termina la fibra en la casa. A la derecha, la orden baja hacia la red y el aviso de «servicio activo» y el uso suben. Este curso vive en la franja de color tierra; las demás se nombran y se enlazan.* ([ver el diagrama](https://aaramirez.github.io/bss/01-que-es-el-bss.html#01-diagrama-1))

## La analogía de la tienda: vitrina, ficha del cliente, carrito, caja y auditoría

> **Imagínalo así.** Piensa en una tienda de barrio que creció hasta tener cien mil clientes fijos. Tiene una **vitrina** con los productos y sus precios. Tiene un **fichero** con una tarjeta por cliente: nombre, dirección, qué compra y si le fía. Cuando alguien pide algo, el vendedor llena una **nota de pedido** (el carrito), y el depósito la despacha. Algunos productos se venden por peso, así que alguien **anota lo que marca la balanza**. A fin de mes, la **caja** suma todo y entrega la cuenta. Cuando el cliente paga, alguien **asienta el pago** en su tarjeta; si no paga, alguien lo **llama para cobrarle**. Y cada tanto, un **auditor** cuenta lo que salió del depósito y lo compara con lo que entró a la caja.

Cada una de esas tareas tiene su sistema en un operador de telecomunicaciones. La vitrina es el **catálogo de productos** (*product catalog*), donde se definen los planes, los precios y las promociones. El fichero es el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), la ficha única de cada cliente. La nota de pedido es la **gestión de pedidos** (*order management*). La balanza es la **mediación** (*mediation*), que recoge lo que la red anota del uso de cada cliente, junto con la **tarificación** (*rating*), que le pone precio. La caja es la **facturación** (*billing*). Asentar el pago es la gestión de **pagos** (*payments*) y su **conciliación** (*reconciliation*) con el banco. Llamar al que no pagó es la **cobranza** (*collections*). Y el auditor es el **aseguramiento de ingresos** (*revenue assurance*).

*Diagrama: **La tienda y el operador, pieza por pieza.** A la izquierda, las tareas de la tienda de barrio, en el orden en que ocurren: vitrina, fichero, nota de pedido, balanza, caja, asiento del pago, cobro al moroso y auditoría. A la derecha, el sistema del operador que hace cada una, con el capítulo del curso que lo abre. La analogía cojea en un punto, marcado en naranja abajo: en la tienda, el depósito es parte del negocio; en el operador, la «mercadería» la entrega la red, que manejan otros sistemas.* ([ver el diagrama](https://aaramirez.github.io/bss/01-que-es-el-bss.html#01-diagrama-2))

La analogía deja ver dos ideas que vuelven en todo el curso.

**La primera: cada tarea tiene su dueño.** El precio vive en la vitrina, no en la tarjeta del cliente. Si el precio cambia, se cambia en un solo lugar y todo lo demás lo lee de ahí. Si la caja tuviera su propia lista de precios, tarde o temprano cobraría un precio viejo. En sistemas, a ese dueño único se le llama la **fuente de verdad** (*single source of truth*): el único sistema autorizado a decir cuánto vale un dato; los demás lo consultan o guardan copias que se actualizan desde él.

**La segunda: el dinero se escapa entre las tareas, no dentro de ellas.** El cajero puede sumar perfecto y el depósito puede despachar perfecto, y aun así la tienda pierde dinero si una nota de pedido nunca llega a la caja. Por eso existe el auditor: no revisa una tarea, cruza dos.

## El mapa en una página: dónde encaja este curso

El libro «Cómo funciona un telco» dedica dos capítulos a estos sistemas, y este curso parte de ellos. El capítulo 33, [«OSS y BSS: el mapa de los sistemas de un telco»](https://aaramirez.github.io/telco/33-oss-y-bss.html), cuenta que un operador usa dos familias de sistemas: los de negocio, que se ocupan del cliente, el producto y el dinero, y los de operación, que se ocupan de la red y el servicio, unidos por una capa de integración. El capítulo 34, [«BSS: del producto a la factura»](https://aaramirez.github.io/telco/34-bss.html), recorre el BSS en el orden en que lo vive un cliente y le dedica unas páginas a cada pieza: el catálogo, el CRM, las órdenes, la mediación, la facturación, la cobranza, el fraude y el aseguramiento de ingresos.

Este curso toma ese mapa y le da a cada región un capítulo entero, con el detalle que hace falta para trabajar con ella:

- **Parte 1, el mapa del negocio** (capítulos 1 y 2): este capítulo y el idioma común de la industria, los marcos de **TM Forum**, la asociación internacional de operadores y proveedores que publica mapas de procesos, de datos y de interfaces.
- **Parte 2, el cliente, el producto y el pedido** (capítulos 3 a 5): el CRM, el catálogo y el pedido comercial.
- **Parte 3, del uso a la factura** (capítulos 6 a 8): la mediación y la tarificación, la facturación, y el prepago y el postpago.
- **Parte 4, el dinero que entra y el que se escapa** (capítulos 9 a 11): los pagos y la conciliación, la cobranza y el aseguramiento de ingresos.
- **Parte 5, arquitectura y cambio** (capítulos 12 y 13): cómo se arma un BSS y cómo se reemplaza sin dejar de facturar.

Lo que no es del negocio se nombra en una línea y se enlaza al curso que es su dueño. El CRM a fondo, con sus canales, campañas y analítica, está en [Sistemas CRM](https://aaramirez.github.io/sistemas-crm/temario.html); la contabilidad, en [Sistemas ERP](https://aaramirez.github.io/sistemas-erp/temario.html), y el mapa de todos los sistemas del operador, en [Arquitectura de sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/temario.html). Así cada tema se explica una sola vez en toda la biblioteca, con la profundidad que merece.

## BSS, OSS y NMS: quién conoce a quién

Tres siglas se cruzan en cualquier conversación sobre los sistemas de un operador, y conviene separarlas desde el principio:

- El **BSS** conoce **al cliente y al dinero**: quién es Carmen, qué contrató, cuánto cuesta, cuánto debe y si pagó.
- El **OSS** conoce **el servicio y los recursos de la red**: qué puerto ocupa Carmen, qué equipo tiene en su casa, qué perfil de velocidad hay que configurar y qué técnico tiene que ir. Lo explica a fondo el curso [OSS: los sistemas que operan la red](https://aaramirez.github.io/oss/temario.html), que sigue el mismo pedido de Carmen, pero por dentro de la red.
- El **NMS** **vigila la red** en tiempo real: qué equipos están encendidos, qué enlaces se saturan, qué alarmas suenan. Es la herramienta del **NOC** (*Network Operations Center*, centro de operaciones de red), y lo explica el curso [NMS: la gestión de red](https://aaramirez.github.io/nms/temario.html).

La mejor forma de ver la frontera es mirar a la misma clienta desde los tres lados. Para el BSS, Carmen es «la clienta 48214, con la cuenta de facturación `CF-48214`, que tiene “Hogar 500 + Voz” a US$52 por mes (US$39 los tres primeros meses), factura el día 8, vence el 23 y está al día». Para el OSS, es «la ONT con número de serie `EJMP0002D214`, conectada al puerto 6 de la caja `NAP-ACA-14` y colgada del puerto `0/5/3` de la `OLT-NORTE-1`, con un perfil de 500/250 Mbps y la línea `(02) 555-0148`». Para el NMS, Carmen es «una ONT en línea que recibe −21,4 dBm de luz y no tiene alarmas».

*Diagrama: **La misma clienta, vista desde tres sistemas.** Tres columnas. A la izquierda, el BSS ve a Carmen como cliente: su número de cliente, su plan, su precio, su cuenta, su ciclo y si está al día. En el centro, el OSS la ve como un servicio montado sobre recursos de la red: la ONT, la caja de la manzana, el puerto de la OLT, el perfil de velocidad y la línea de voz. A la derecha, el NMS la ve como un equipo vigilado: en línea o no, cuánta luz recibe, si tiene alarmas. Las flechas de abajo muestran los tres cruces que más importan: la orden de activación baja del BSS al OSS; el aviso de «servicio activo» sube del OSS al BSS, y con él empieza la factura; y una alarma del NMS puede terminar en un reclamo que se atiende desde la ficha del cliente.* ([ver el diagrama](https://aaramirez.github.io/bss/01-que-es-el-bss.html#01-diagrama-3))

Ninguno de los tres sirve sin los otros. El BSS vende un plan que solo existe cuando el OSS lo configura; el OSS configura un servicio que solo se cobra si el BSS se entera de que está activo; y el NMS avisa de una falla que solo se convierte en un reclamo bien atendido si la agente, desde la ficha del cliente, puede verla. Entre el BSS y el OSS suele haber además una capa de **integración** (*integration*) o un **orquestador** (*orchestrator*), el sistema que traduce «activar “Hogar 500 + Voz” para Carmen» en las tareas técnicas que la red necesita, en el orden correcto. En Fibra Ejemplo, el pedido comercial `PC-48213` que nace en el BSS llega al OSS como la orden de servicio `OS-77120`. El capítulo 38 de «Cómo funciona un telco», [«El orquestador»](https://aaramirez.github.io/telco/38-el-orquestador.html), lo cuenta, y el curso OSS lo abre a fondo.

Hay una regla sencilla para saber de qué lado cae un dato: **si cambia cuando cambia la red, es del OSS; si cambia cuando cambia el contrato, es del BSS.** Un año después, Carmen se muda al barrio Los Pinos, que cuelga de otra OLT en otra central: su puerto, su caja y quizá su ONT cambian, pero su número de cliente, su precio y su deuda no. Si en cambio Carmen subiera de plan sin moverse de casa, cambiaría su precio, pero no su puerto.

## Las piezas del BSS

Con la tienda en la cabeza, el BSS de un operador de fibra tiene ocho piezas. Cada una tiene su capítulo en este curso; aquí basta con saber qué hace y qué guarda.

**El CRM** (capítulo 3) es la ficha única del cliente. Guarda a la persona, sus documentos, sus direcciones, sus **cuentas de facturación** (*billing accounts*, a quién y cómo se le cobra) y sus servicios, junto con la historia de cada contacto: llamadas, pedidos, facturas, reclamos. Es la pantalla más usada del operador.

**El catálogo de productos** (capítulo 4) define lo que se vende: planes, precios, paquetes, promociones y las reglas de quién puede comprar qué. Un buen catálogo hace que lanzar un plan nuevo sea configurar, no programar.

**La gestión de pedidos** (capítulo 5) convierte una venta en una orden clara: valida que el plan exista, que haya cobertura y que el cliente pueda comprarlo; la sigue por sus estados, y le entrega al OSS lo que la red tiene que hacer.

**La mediación y la tarificación** (capítulo 6) son la aduana entre la red y la factura. La red anota cada llamada en un **CDR** (*Call Detail Record*, registro de detalle de llamada) y cada sesión de Internet en registros de consumo; la mediación los recoge, los limpia y quita los repetidos, y la tarificación les pone precio según el plan: las llamadas de Carmen a celulares, por ejemplo, a US$0,05 el minuto.

**La facturación** (capítulo 7) junta cada mes los cargos fijos, los cargos por uso y los descuentos de cada cuenta, separa el impuesto que ya viene incluido en los precios y emite la factura. Corre por **ciclos de facturación** (*billing cycles*): grupos de clientes que cierran su mes en fechas distintas.

**El prepago y el postpago** (capítulo 8) no son una pieza aparte, sino dos formas de cobrar que cambian cómo trabajan las demás. En el **postpago** (*postpaid*) el cliente recibe el servicio y después paga la factura; en el **prepago** (*prepaid*) paga antes, con un saldo que se descuenta.

**Los pagos y la conciliación** (capítulo 9) reciben el dinero por todos los medios (agentes, transferencias, tarjetas, débito automático, billeteras), lo aplican a la factura correcta y cuadran cada día lo registrado con lo que dice el banco.

**La cobranza** (capítulo 10) actúa cuando el pago no llega: avisa, negocia, suspende y, si hace falta, da por perdida la deuda. Su meta es recuperar el dinero sin perder al cliente.

**El aseguramiento de ingresos** (capítulo 11) es el auditor: cruza la red con el negocio para encontrar servicios activos que nadie factura, descuentos que nunca vencen y fraudes.

> **Laboratorio interactivo: ¿Qué sistema guarda este dato?**
>
> Arrastra cada uno de los quince datos al sistema que es su fuente de verdad; en el celular, toca el dato y después el sistema. Algunos son del BSS y otros no: el puerto de la OLT y la luz de la ONT tienen otros dueños. Cada respuesta explica por qué; al final, mira cuántos acertaste al primer intento y cuáles confundiste.
>
> Toca un dato para elegirlo (o arrástralo) y después toca el sistema que es su dueño. Los recuadros punteados en azul no son del BSS.
>
> Se usa en la página: https://aaramirez.github.io/bss/01-que-es-el-bss.html#01-lab-1

Fíjate en los datos que más se confunden: la dirección de instalación (el CRM la guarda; el OSS la usa para saber qué caja de la calle le toca), el precio del plan (vive en el catálogo aunque aparezca en la factura) y el saldo de la cuenta (lo lleva la facturación, pero quien actúa cuando se vence es la cobranza). Cuando dos áreas discuten porque «en mi sistema dice otra cosa», casi siempre una de ellas está mirando una copia en lugar de la fuente de verdad.

### Práctica (en el navegador): Lee una factura con ojos de BSS

Toma una factura tuya de Internet, de teléfono o de celular, en papel o en PDF desde el portal de tu operador. Si no tienes una a mano, usa la segunda factura de Carmen, la de enero, que está aquí abajo. Solo se lee: no hace falta entrar a ningún sistema.

```
FIBRA EJEMPLO · Factura FAC-0204821 · Emitida el 8 de enero
Cliente 48214 · Carmen Díaz · Documento: (ficticio)
Cuenta de facturación CF-48214 · Ciclo del día 8
Servicio: Las Acacias, casa 214 · Línea (02) 555-0148

Cargos fijos, del 8 de enero al 7 de febrero (por adelantado)
  Hogar 500 (500/250 Mbps) ...................... 45,00
  + Voz ..........................................  7,00
  Promoción web 25 % (mes 2 de 3) ............... -13,00
Uso de voz, del 8 de diciembre al 7 de enero (mes vencido)
  Llamadas a fijos locales (41 min) ............. incluidas
  Llamadas a celulares (22 min x 0,05) ..........  1,10
  Larga distancia nacional (15 min x 0,03) ......  0,45
TOTAL A PAGAR (US$, impuesto incluido) .......... 40,55
  Incluye impuesto de ejemplo (15 %) ............  5,29
Vence: 23 de enero · Forma de pago: débito automático
Saldo anterior: 0,00 · Último pago: 23 de diciembre (factura FAC-0104821)
```

1. Marca cada línea con la pieza del BSS que la produjo: el CRM (los datos del titular), la facturación (el número de factura, la cuenta, el ciclo y las fechas), el catálogo (el nombre del plan, su precio, la promoción), la mediación y la tarificación (el uso de voz), los pagos (el último pago y la forma de pago) y la cobranza (el saldo anterior, si hubiera deuda).
2. Fíjate en los dos períodos: los cargos fijos son del mes que empieza y la voz es del mes que terminó. ¿Por qué crees que se cobran distinto?
3. Busca algo que la factura no diga y que el operador sí sabe: ¿aparece el puerto de la OLT o la luz que recibe la ONT?
4. Si usas una factura tuya, busca el número de cuenta y el de cliente: ¿son el mismo número o dos distintos?

**Qué observar:** una sola hoja junta el trabajo de al menos seis piezas del BSS, y cada línea tiene un dueño distinto. Los datos técnicos de la red no aparecen, porque son del OSS. En la factura de Carmen, la clienta (48214) y la cuenta (`CF-48214`) son dos identificadores: es la separación entre la persona y la cuenta que se le cobra, que el capítulo 3 explica. Si tu factura muestra un período que no coincide con el mes calendario, estás viendo un ciclo de facturación, y si mezcla cargos por adelantado y por mes vencido, estás viendo la decisión que el capítulo 7 discute.

## Quién usa cada pieza

El BSS no es una herramienta del área de sistemas. En un operador mediano, casi todas las áreas trabajan en él todos los días, cada una con su pantalla y sus permisos:

- **Ventas** vive en el catálogo y en los pedidos: consulta qué planes puede ofrecer en una dirección, arma la oferta, carga el pedido y sigue si se instaló. También usa el CRM para trabajar a sus **prospectos** (*leads*), las personas interesadas que todavía no compraron.
- **Atención al cliente** vive en el CRM: abre la ficha, ve los servicios, las facturas y los pagos, explica cargos y registra cada contacto. Los canales por donde llega el cliente (teléfono, WhatsApp, chat) y cómo se reparten las llamadas son tema del curso [Cómo funciona un call center](https://aaramirez.github.io/call-center/temario.html).
- **Mercadeo** diseña los planes y las promociones en el catálogo, y usa los datos del CRM para sus campañas.
- **Finanzas** recibe de la facturación los ingresos del mes, concilia los pagos con los bancos y lleva las **cuentas por cobrar** (*accounts receivable*) al sistema contable de la empresa, el **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales).
- **Cobranza** trabaja la cartera vencida: decide a quién avisar, a quién suspender y con quién firmar un acuerdo de pago.
- **Auditoría y aseguramiento de ingresos** cruza los sistemas buscando lo que se entregó y no se cobró, y revisa quién cambió qué.
- **Sistemas** (o tecnología) mantiene las piezas, las integra entre sí y con la red, y corre los ciclos de facturación.

*Diagrama: **Quién usa cada pieza.** Una tabla: las filas son las siete áreas del operador; las columnas, las ocho piezas del BSS. Un círculo lleno quiere decir que el área escribe en esa pieza (carga, cambia o aprueba datos); un círculo vacío, que solo consulta; una celda vacía, que no la usa a diario. Recorre una fila para ver cuántas piezas toca un área en un día normal, o una columna para ver cuántas áreas dependen de una pieza. El CRM es la columna más llena: todas las áreas lo usan.* ([ver el diagrama](https://aaramirez.github.io/bss/01-que-es-el-bss.html#01-diagrama-5))

Dos consecuencias de esta tabla importan para cualquiera que trabaje en un operador. La primera: **un error en una pieza lo pagan otras áreas**. Si mercadeo carga mal una promoción en el catálogo, quien recibe las llamadas es atención, quien ve caer los ingresos es finanzas y quien lo detecta, meses después, es auditoría. La segunda: **los permisos tienen que seguir a la tabla**. Que todos puedan ver el CRM es necesario; que todos puedan cambiar un precio o borrar una deuda es un riesgo.

> **En la práctica.** Antes de pedirle un dato a otra área, pregunta qué sistema es su fuente de verdad. ¿Cuánto debe un cliente? Facturación y cobranza. ¿Qué plan tiene? El CRM, que lo toma del pedido completado. ¿Cuánto cuesta ese plan hoy? El catálogo. ¿Está conectado? El OSS o el NMS, no el BSS. Ir directo a la fuente ahorra correos, evita decisiones tomadas con una planilla vieja y, cuando las fuentes no coinciden, muestra justo el punto donde hay que corregir algo.

## La clienta y el operador que recorren el curso

Para que las ideas no queden en el aire, todo el curso sigue a un mismo operador y a una misma clienta, los dos inventados.

**El operador** es **Fibra Ejemplo**, el mismo de los cursos [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html) y OSS. Tiene unos cien mil clientes de **FTTH** (*Fiber To The Home*, fibra hasta el hogar) en tres ciudades, atendidos desde ocho centrales. Casi todos son de postpago; el capítulo 8 suma una línea prepago. Las cifras son de ejemplo, en dólares y con un impuesto de ejemplo del 15 % ya incluido, como se anuncian los precios en muchos países de la región:

| Oferta | Velocidad (bajada/subida) | Precio mensual |
|---|---|---|
| Hogar 200 | 200/100 Mbps | US$30 |
| Hogar 500 | 500/250 Mbps | US$45 |
| Hogar 1000 | 1.000/500 Mbps | US$65 |
| « + Voz» (línea fija) | — | +US$7 |
| IP fija | — | +US$10 |

La instalación cuesta US$40, salvo en la web, donde es gratis a cambio de una **permanencia** (*minimum term*) de doce meses: quien se va antes paga la parte de la instalación que le falta cubrir. Con la voz, las llamadas a fijos locales están incluidas, las de celulares cuestan US$0,05 el minuto y las de larga distancia nacional, US$0,03. Los cargos fijos se cobran por adelantado y la voz, por mes vencido. La factura no le suma el impuesto al precio: muestra cuánto del total es impuesto (las reglas reales cambian en cada país). Los clientes se reparten en cuatro ciclos, con corte los días 1, 8, 15 y 22, y cada factura vence quince días después de su corte. Si no llega el pago, la cobranza avisa por SMS al día siguiente del vencimiento y por WhatsApp a la semana, y al día 15 de mora suspende parcialmente el servicio: lo deja en 1 Mbps y lleva el navegador a una página que explica cómo pagar.

**La clienta** es **Carmen Díaz**, de la casa 214 de Las Acacias. Su historia ocupa todo el curso, un capítulo por vez:

1. El miércoles 3 de diciembre a las 20:04 contrata «Hogar 500 + Voz» en la web: nace el pedido comercial `PC-48213`, que baja al OSS como la orden `OS-77120`. El viernes 5 a las 11:05 ya navega (capítulos 3, 4 y 5).
2. Sus llamadas pasan por la mediación y la tarificación (capítulo 6).
3. El 8 de diciembre sale su primera factura, la `FAC-0104821`. Como no la entiende, llama, y la atiende Lucía, agente de Contacto Uno, el centro de contacto que atiende a Fibra Ejemplo, que mira toda su historia en una sola pantalla del CRM (capítulos 3 y 7).
4. En julio se le vence la tarjeta del débito automático: el cobro se rechaza, recibe el SMS y el WhatsApp, y paga por la app al noveno día. Nunca llegan a suspenderla (capítulos 9 y 10).
5. Un año después se muda a Los Pinos con su mismo número de teléfono; ya cumplió la permanencia. Tiempo después se da de baja: le llega una factura final prorrateada y devuelve la ONT (capítulos 5 y 7).

Sus vecinos completan lo que a Carmen no le pasa. Elena Paredes sube de «Hogar 200» a «Hogar 500» a mitad de su ciclo, y su factura tiene que repartir el mes entre los dos precios (capítulo 7). Marcos Ibáñez no paga una factura, queda suspendido y paga en efectivo en un agente (capítulos 9 y 10). Mientras tanto, el aseguramiento de ingresos busca a quienes navegan sin que nadie les facture (capítulo 11), y en la parte 5 el operador cambia su BSS sin que ninguno de ellos lo note.

*Diagrama: **El recorrido de Carmen por el BSS.** Cinco participantes, de izquierda a derecha: Carmen, el CRM con los pedidos, el OSS (fuera del BSS, en azul), la mediación con la facturación, y los pagos con la cobranza. El tiempo corre hacia abajo, en cinco fases que se ven a la derecha. En la venta (① y ②), Carmen contrata el miércoles a las 20:04 y el BSS valida su identidad, su crédito y la cobertura y crea el pedido `PC-48213`. En la activación (③ a ⑤), el pedido baja al OSS como la orden `OS-77120`, el OSS instala y avisa «servicio activo» el viernes a las 11:05, y recién entonces se abre la facturación. En el uso (⑥), la red manda los registros de las llamadas a la mediación. En la factura (⑦), el ciclo del día 8 cierra y la factura `FAC-0104821` llega a Carmen. En el cobro (⑧ a ⑩), el débito automático paga el día del vencimiento, el pago se concilia y, solo si hubiera habido suspensión, la cobranza pediría reconectar (la línea punteada).* ([ver el diagrama](https://aaramirez.github.io/bss/01-que-es-el-bss.html#01-diagrama-4))

Muévete por ese recorrido día a día. Mira cómo, en un mes normal, cada pieza actúa en su momento y le pasa la posta a la siguiente, y qué cambia el mes en que el pago no llega.

> **Laboratorio interactivo: El mes de una clienta**
>
> Avanza día por día, o de un evento al siguiente, por el primer mes de Carmen como clienta: de la compra del 3 de diciembre a su segunda factura. En cada evento se encienden los sistemas que actúan y la lectura explica qué hace cada uno. Después elige «Julio: el débito se rechaza» y mira qué piezas nuevas entran en juego y en qué día habría llegado la suspensión.
>
> Se usa en la página: https://aaramirez.github.io/bss/01-que-es-el-bss.html#01-lab-2

> **Un caso real.** Un operador FTTH de la región tenía el precio de cada plan en dos lugares: en el catálogo, que usaban la web y los vendedores, y en una tabla propia del sistema de facturación, que alguien actualizaba a mano. Un año subió los precios, actualizó el catálogo y olvidó la tabla. Durante dos ciclos, los clientes nuevos firmaron con el precio nuevo y se les facturó el viejo. Nadie reclamó, porque la diferencia era a su favor, y el error apareció recién en la revisión del trimestre. La corrección dejó una lección que se repite en todo el curso: el precio tiene un solo dueño, y los demás sistemas lo leen de ahí, no lo copian.

En el capítulo 2 aprenderás el idioma con que la industria ordena todo esto, para que el CRM, el catálogo y la facturación de distintos proveedores se entiendan entre sí. Desde el capítulo 3, Carmen empieza su recorrido.

La idea con la que cierra este capítulo es la que ordena todo el curso: **cada dato del negocio tiene un solo sistema dueño, y saber cuál es evita la mitad de los errores.**

### Pruébate

- **¿Qué tres cosas conoce el BSS que no le corresponden al OSS?**
  Respuesta: Al cliente, el producto y el dinero: quién es, qué contrató y a qué precio, cuánto debe y si pagó. El OSS conoce el servicio y los recursos de la red, y el NMS vigila la red en tiempo real.
- **En la analogía de la tienda, ¿qué sistema es la balanza y por qué hace falta en un operador de fibra con tarifa plana?**
  Respuesta: La mediación con la tarificación: recoge lo que la red anota del uso y le pone precio. Aunque Internet sea de tarifa plana, la voz (como las llamadas de Carmen a celulares), los excedentes y algunos servicios se cobran por uso.
- **Carmen se muda a Los Pinos, que cuelga de otra OLT. ¿Qué datos cambian y en qué sistema?**
  Respuesta: Cambian el puerto, la caja y quizá la ONT, que son datos del OSS. No cambian su número de cliente, su precio ni su deuda, que son del BSS. Es la regla: si cambia con la red, es del OSS; si cambia con el contrato, es del BSS.
- **¿Qué es la fuente de verdad de un dato?**
  Respuesta: El único sistema autorizado a decir cuánto vale ese dato; los demás lo consultan o guardan copias que se actualizan desde él.
- **¿Por qué el aseguramiento de ingresos no revisa una sola pieza?**
  Respuesta: Porque el dinero se escapa entre las piezas: un servicio activo en la red que nunca llegó a la facturación no aparece en ningún reporte de un solo sistema. Solo se ve cruzando listas.
- **En la factura de enero de Carmen, ¿por qué los cargos fijos son de enero y la voz es de diciembre?**
  Respuesta: Porque Fibra Ejemplo cobra los cargos fijos por adelantado y el uso por mes vencido: el precio del plan se conoce antes, pero las llamadas solo se pueden cobrar después de hacerlas y de que la mediación las cuente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un asiento contable y cómo se reconoce un ingreso que el cliente paga por adelantado?
   Pista: busca «ingreso diferido» y «asiento contable de ingresos».
2. ¿Qué es el ARPU (*Average Revenue Per User*) y por qué los operadores que cotizan en bolsa lo publican cada trimestre?
   Pista: busca el informe trimestral de un operador que cotice en bolsa.
3. ¿Quién asigna los números de telefonía fija en tu país y qué es un plan de numeración?
   Pista: busca el plan de numeración en el sitio de tu regulador de telecomunicaciones.
4. ¿Qué es la portabilidad numérica y qué sistemas del operador tienen que enterarse cuando un cliente se lleva su número a otra empresa?
5. ¿Qué diferencia hay entre un dBm y un dB, la unidad con que el NMS mide la luz que recibe la ONT?
   Pista: busca «dBm potencia óptica».

### Para saber más

- [OSS y BSS: el mapa de los sistemas de un telco, capítulo 33 de Cómo funciona un telco](https://aaramirez.github.io/telco/33-oss-y-bss.html) · lectura
- [BSS: del producto a la factura, capítulo 34 de Cómo funciona un telco](https://aaramirez.github.io/telco/34-bss.html) · lectura
- [Business support system (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Business_support_system) · lectura
- [OSS/BSS (Wikipedia)](https://es.wikipedia.org/wiki/OSS/BSS) · lectura
