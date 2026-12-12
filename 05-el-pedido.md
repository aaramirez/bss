---
titulo: "El pedido comercial: de la venta a la orden"
curso: "BSS: los sistemas del negocio del operador"
posicion: "Capítulo 05 de 13"
url: https://aaramirez.github.io/bss/05-el-pedido.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El pedido comercial: de la venta a la orden

*Entre el clic en «Contratar» y la orden que recibe la red hay un documento que casi nadie ve: el pedido comercial. Este capítulo sigue el de Carmen desde el carrito hasta que se completa, con sus validaciones, sus estados, sus tipos y los pedidos que se traban en el camino.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/05-el-pedido.html.

Un miércoles a las 20:00, Carmen Díaz abre la web de Fibra Ejemplo desde el sofá de su casa, la 214 de Las Acacias. Escribe su dirección, elige «Hogar 500», le suma la telefonía fija y ve el total: US$52 al mes, que con la promoción web de diciembre quedan en US$39 los tres primeros meses, y la instalación gratis. Llena sus datos, acepta el contrato y, a las 20:04, aprieta «Contratar». Un minuto después le llega un correo: «Recibimos tu pedido PC-48213».

Para Carmen, el trámite terminó. Para Fibra Ejemplo, ese número es el comienzo de un documento que va a vivir dos días, va a pasar por media docena de sistemas y va a decidir tres cosas que importan mucho: qué tiene que hacer la red, desde cuándo se le cobra a Carmen y qué le prometió el operador. Ese documento es el **pedido comercial** (*product order*, pedido de producto), y es el tema de este capítulo.

El capítulo 4 mostró el catálogo, de donde sale lo que Carmen eligió. Aquí seguimos lo que pasa después del clic: cómo se arma el carrito, qué se valida antes de aceptar, por qué estados pasa el pedido, qué cambia según el tipo de pedido, cómo se le entrega al **OSS** (*Operations Support Systems*, sistemas de soporte a la operación) una orden clara y qué pasa cuando el pedido se traba.

> **Imagínalo así.** Piensa en un restaurante. El mozo anota la **comanda**: qué platos, con qué cambios («sin cebolla»), para qué mesa y a qué precio, según la carta del día. Antes de llevarla a la cocina pregunta lo que hace falta («¿queda pescado?») y confirma con el cliente. La cocina recibe la comanda sin precios: solo le importa qué cocinar. La caja recibe los precios, no la receta. Y la comanda sigue viva hasta que el último plato llega a la mesa, porque es la única hoja que sabe qué se pidió, qué ya salió y qué falta.

En un operador, la carta es el catálogo; la comanda es el pedido comercial; la cocina es el OSS, que sabe cómo se hace cada servicio en la red; y la caja es la facturación. El pedido es la hoja que une a los tres.

## Cotización y carrito: lo que el vendedor arma con el cliente

Todo pedido empieza como una pregunta: «¿qué me ofreces y cuánto me cuesta?». La respuesta se arma de dos maneras, según el cliente.

El **carrito de compras** (*shopping cart*) es la forma rápida, la de la web, la app o un vendedor en la tienda. Va juntando productos del catálogo, calcula el total y no compromete a nadie hasta que el cliente confirma. Es lo que usó Carmen. Así quedó su carrito:

| Línea | Qué es | Tipo de cargo | Precio |
|---|---|---|---|
| Hogar 500 | Internet de 500/250 Mbps | recurrente, mensual | US$45 |
| « + Voz» | línea fija `(02) 555-0148` | recurrente, mensual | US$7 |
| Promoción web de diciembre | 25 % de descuento los 3 primeros meses | descuento sobre los recurrentes | −US$13 al mes |
| Instalación | cargo único | único | US$40, bonificada al 100 % en la web |
| ONT en comodato | el equipo de la casa, prestado | sin cargo | US$0 (US$60 si no se devuelve en la baja) |
| Permanencia | 12 meses | condición del contrato | — |

El total mensual es US$39 los tres primeros meses y US$52 después, con el impuesto de ejemplo del 15 % incluido, como todos los precios de Fibra Ejemplo; la factura desglosa esa parte (capítulo 7).

Fíjate en que el carrito tiene más líneas que el folleto. La promoción, la bonificación de la instalación, el equipo prestado y la permanencia no son «productos» que Carmen quiera, pero son parte de lo que se acordó, y alguien tendrá que acordarse de ellos dentro de tres meses (cuando termina el descuento), dentro de doce (cuando termina la permanencia) y el día de la baja (cuando hay que recuperar la **ONT**, *Optical Network Terminal*, terminal de red óptica, el equipo donde termina la fibra en la casa).

La **cotización** (*quote*) es la forma formal, la de las empresas. Una empresa con cinco sucursales que pide fibra con IP fija en todas (una dirección **IP**, *Internet Protocol*, que no cambia) no compra con un clic: pide una propuesta, la compara con la de otros operadores y la aprueba alguien con firma. La cotización tiene **vigencia** (*validity*), porque los precios cambian; puede llevar descuentos que necesitan la **aprobación** de un gerente, y pasa por estados propios: en preparación, aprobada internamente, aceptada por el cliente, rechazada o vencida. Cuando el cliente la acepta, la cotización se convierte en pedido sin volver a escribir nada.

Las dos tienen su API en **TM Forum**, la asociación de la industria que el capítulo 2 presentó: la **TMF663** (*Shopping Cart*) para el carrito y la **TMF648** (*Quote Management*) para la cotización. Una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es la puerta por la que un programa le pide algo a otro, con reglas fijas.

Hay una regla que vale para las dos: **el pedido guarda el precio acordado, no el precio del catálogo.** Si mercadeo cambia el precio de «Hogar 500» mañana, el pedido de Carmen sigue diciendo US$45, porque eso fue lo que ella aceptó. El catálogo es la fuente de verdad de los precios que se venden hoy; el pedido es la fuente de verdad de lo que se le vendió a cada uno.

## Validaciones antes de aceptar: factibilidad, crédito y documentos

Antes de que el pedido de Carmen exista como compromiso, el sistema tiene que contestar tres preguntas. Si alguna da «no», es mucho mejor saberlo ahora que cuando el técnico ya está en la puerta.

**¿Se puede instalar ahí?** Es la **factibilidad** (*feasibility*). La pregunta la hace el **BSS** (*Business Support Systems*, los sistemas del negocio del operador), pero la respuesta es del OSS, que es el único que sabe si en la manzana 14 hay una caja **NAP** (*Network Access Point*, punto de acceso a la red) con un puerto libre y si el puerto de la **OLT** (*Optical Line Terminal*, terminal de línea óptica) del que cuelga aguanta un plan de 500 megas. En la web de Fibra Ejemplo la pregunta se hace dos veces: cuando Carmen escribe su dirección, para mostrarle solo los planes que se pueden dar ahí, y justo antes de confirmar, porque entre las dos un vecino pudo haber tomado el último puerto. Del lado del negocio, la pregunta viaja por la **TMF679** (*Product Offering Qualification*, calificación de la oferta de producto): «¿puedo venderle Hogar 500 + Voz a esta dirección?». El BSS la traduce en una pregunta de servicio para el OSS, por la **TMF645** (*Service Qualification*, calificación del servicio). Cómo responde el OSS, y cómo aparta el puerto mientras tanto, lo explica el curso [OSS: los sistemas que operan la red](https://aaramirez.github.io/oss/temario.html).

**¿Le podemos prestar?** En postpago, el operador entrega un mes de servicio antes de cobrarlo y deja en la casa un equipo que vale US$60. Por eso consulta el **crédito** (*credit check*): el historial del cliente con el propio operador (¿tiene deudas de un servicio anterior?) y, donde la ley lo permite, un **buró de crédito** (*credit bureau*). La respuesta no es solo sí o no. Puede ser «sí», «sí, pero con un depósito en garantía», «sí, pero sin equipos adicionales» o «no en postpago, pero sí en prepago», que el capítulo 8 explica.

**¿Es quien dice ser?** La **validación de identidad y documentos** (*identity verification*) comprueba que el documento exista, que el nombre coincida y, cada vez más, que la persona que llena el formulario sea la dueña del documento, con una foto o un código al celular. Es la primera defensa contra el **fraude de suscripción** (*subscription fraud*), contratar con datos ajenos y desaparecer con el equipo; el curso [Antifraude](https://aaramirez.github.io/antifraude/temario.html) lo trata a fondo.

El capítulo 3 explicó cómo funcionan la evaluación de crédito y la validación de identidad dentro del **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente). Lo que importa aquí es **cuándo** se llaman y **qué pasa con la respuesta**. Tres reglas ordenan eso:

1. **Lo barato primero.** La factibilidad cuesta milisegundos y no molesta a nadie; consultar el buró cuesta dinero y deja una huella en el historial del cliente. Por eso la factibilidad va al principio y el crédito, cuando el cliente ya eligió.
2. **Una respuesta negativa tiene que decir qué hacer.** «Sin cobertura» debería venir con «te avisamos cuando lleguemos a tu calle»; «crédito rechazado», con la alternativa en prepago o con depósito.
3. **El catálogo se vuelve a revisar al confirmar.** Las reglas de elegibilidad y compatibilidad del capítulo 4 (por ejemplo, «la IP fija solo junto con un plan de Internet» o «una sola promoción de bienvenida por cliente») se aplican otra vez sobre el pedido final, porque el carrito pudo cambiar.

En el caso de Carmen, las tres respuestas fueron «sí» en menos de diez segundos. El crédito miró que el documento ficticio de Carmen no tenía deudas con Fibra Ejemplo, y la factibilidad devolvió el puerto 6 de la `NAP-ACA-14`, apartado a su nombre.

## El pedido y sus estados

A las 20:04, cuando Carmen aprieta «Contratar», el carrito se convierte en pedido. El **gestor de pedidos** (*order management*, gestión de pedidos) del BSS lo recibe, le pone número, lo guarda y le contesta a la web en menos de un segundo. El trabajo de verdad empieza después, y se ve mejor mensaje por mensaje.

*Diagrama: **El pedido de Carmen, mensaje por mensaje.** Cinco participantes, de izquierda a derecha: Carmen, que compra y recibe los avisos; la web; el gestor de pedidos del BSS; el CRM con la facturación, y el OSS (fuera del BSS, en azul). El tiempo corre hacia abajo, en cuatro fases que se ven a la derecha. En la venta (① a ③), la web pregunta si se puede vender el plan en esa dirección, el BSS lo consulta con el OSS y la web manda el pedido confirmado. En la aceptación (④ y ⑤), el gestor contesta con el número `PC-48213` y manda la orden de servicio al OSS, que la acepta como `OS-77120`. En la ejecución (⑥ y ⑦), los avisos del OSS se vuelven mensajes para Carmen: instalación agendada y técnico en camino. En el cierre (⑧ a ⑩), el OSS avisa «servicio activo», el gestor da el pedido por completado y la facturación empieza a cobrar desde ese momento. A la izquierda de cada fase, la hora: miércoles a las 20:04 al principio y viernes a las 11:05 al final.* ([ver el diagrama](https://aaramirez.github.io/bss/05-el-pedido.html#05-diagrama-1))

Así se ve, resumido, el pedido que la web le manda al gestor de pedidos por la **TMF622** (*Product Ordering*, pedidos de producto), la API de TM Forum para esto. Está escrito en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), un formato de texto con campos con nombre, y viaja por **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto), el mismo de la web. No hace falta leerlo entero: fíjate en que sí lleva precios, cliente y cuenta, al revés de la orden que verá el OSS.

```
POST /tmf-api/productOrderingManagement/v4/productOrder
{
  "channel": [ { "name": "web" } ],
  "relatedParty": [ { "id": "48214", "role": "customer" } ],
  "billingAccount": { "id": "CF-48214" },
  "productOrderItem": [
    {
      "id": "1",
      "action": "add",
      "productOffering": { "name": "Hogar 500" },
      "itemTerm": [ { "name": "permanencia", "duration": { "amount": 12, "units": "month" } } ],
      "itemPrice": [ {
        "priceType": "recurring", "recurringChargePeriod": "month",
        "price": { "taxIncludedAmount": { "unit": "USD", "value": 45 } },
        "priceAlteration": [ {
          "name": "Promoción web de diciembre", "priceType": "recurring",
          "applicationDuration": 3,
          "price": { "percentage": 25 }
        } ]
      } ],
      "product": { "place": [ { "role": "instalacion", "id": "DIR-ACA-14-214" } ] }
    },
    {
      "id": "2",
      "action": "add",
      "productOffering": { "name": "+ Voz" },
      "productOrderItemRelationship": [ { "id": "1", "relationshipType": "reliesOn" } ]
    }
  ]
}
```

Tres detalles valen la pena. Cada línea lleva una **acción** (*action*): `add` (agregar), `modify` (modificar), `delete` (quitar) o `noChange` (sin cambio); la sección siguiente muestra que de esa acción depende casi todo. La voz declara que **depende** de la línea 1, porque no hay teléfono sin acceso. Y la permanencia viaja como un **plazo** (*term*) del ítem, no como un comentario: así otro sistema puede calcular, dentro de cinco meses, cuánto falta.

Desde que nace hasta que termina, el pedido tiene un **estado** (*state*). El temario de este curso los nombra en español como borrador, enviado, en curso, completado y cancelado; la TMF622 los afina en una lista fija para que todos los sistemas usen las mismas palabras:

| Estado de la TMF622 | En palabras | Qué quiere decir |
|---|---|---|
| `draft` | borrador | El carrito ya tiene datos del cliente, pero nadie confirmó (aparece en la versión 5 de la API) |
| `acknowledged` | enviado | Recibido y con número; todavía no empezó a ejecutarse |
| `rejected` | rechazado | No pasó una validación; no se hizo nada |
| `inProgress` | en curso | Se está ejecutando: la orden ya está en el OSS |
| `pending` | pendiente | Espera algo del cliente, como confirmar la cita o subir un documento |
| `held` | retenido | Detenido por un problema que alguien tiene que resolver |
| `completed` | completado | Todo lo pedido quedó hecho |
| `partial` | parcial | Unas líneas sí y otras no: Internet activo, voz pendiente |
| `failed` | fallido | No se pudo hacer nada |
| `assessingCancellation`, `pendingCancellation`, `cancelled` | cancelado | Los tres pasos de una cancelación: evaluar si se puede, deshacer y quedar cancelado |

*Diagrama: **Los estados de un pedido comercial.** Cada caja es un estado de la TMF622 con su nombre en español, y cada flecha, un cambio posible con lo que lo provoca. El camino feliz va por arriba, de izquierda a derecha: borrador, enviado, en curso, completado. Del enviado sale el rechazo, si una validación falla. Del en curso se baja a pendiente cuando se espera al cliente y a retenido cuando hay un problema, y desde los dos se vuelve a en curso. Al final hay tres salidas: completado en verde, parcial en naranja y fallido en rojo. Abajo, la rama de la cancelación, que puede salir de cualquier estado anterior al final. Al pie, en gris, el estado que toma el producto de Carmen en cada momento: creado, pendiente de activar y activo.* ([ver el diagrama](https://aaramirez.github.io/bss/05-el-pedido.html#05-diagrama-2))

Hay un segundo juego de estados que no hay que confundir con el del pedido: el del **producto** que el pedido crea. Cuando el pedido de Carmen se acepta, el BSS anota en su **inventario de productos** (*product inventory*, la API **TMF637**) que Carmen tiene un «Hogar 500» y un «+ Voz», en estado `pendingActive` (pendiente de activar). Cuando el pedido se completa, los dos pasan a `active` (activo), y esa fecha, el viernes a las 11:05, es la que la facturación toma como **inicio del cobro**. El pedido es el trámite; el producto es lo que queda cuando el trámite termina, y vive años.

### Práctica (en la terminal): Lee el contrato de un pedido de producto

TM Forum publica en GitHub sus APIs abiertas, gratis y sin registro. Vas a descargar la especificación de la TMF622 y leer qué estados puede tener un pedido, qué acciones admite cada línea y qué estados toma el producto que el pedido crea. Solo descargas un archivo de texto a tu carpeta actual; no te conectas a ningún sistema de un operador.

```
# Windows (PowerShell)
curl.exe -sL -o tmf622.json https://raw.githubusercontent.com/tmforum-apis/TMF622_ProductOrder/main/TMF622-ProductOrder-v4.0.0.swagger.json
$d = Get-Content tmf622.json -Raw | ConvertFrom-Json
$d.definitions.ProductOrderStateType.enum
$d.definitions.OrderItemActionType.enum
$d.definitions.ProductStatusType.enum

# macOS y Linux
curl -sL -o tmf622.json https://raw.githubusercontent.com/tmforum-apis/TMF622_ProductOrder/main/TMF622-ProductOrder-v4.0.0.swagger.json
grep -A 14 '"ProductOrderStateType": {' tmf622.json
grep -A 8 '"OrderItemActionType": {' tmf622.json
grep -A 12 '"ProductStatusType": {' tmf622.json
```

1. En la lista de estados del pedido, ubica los de la tabla de esta sección. Fíjate que `draft` no aparece: en esta versión 4 un pedido nace ya enviado; el borrador llegó con la versión 5.
2. En las acciones, busca las cuatro: `add`, `modify`, `delete` y `noChange`.
3. En los estados del producto, busca `pendingActive`, `active`, `suspended` y `terminated`, y piensa qué tipo de pedido lleva a cada uno. Borra el archivo cuando termines.

**Qué observar:** la especificación separa dos vidas distintas. El pedido vive días y termina en `completed`, `failed` o `cancelled`; el producto nace con el pedido y vive años, pasando por `active`, `suspended` y, al final, `terminated`. Si tu terminal muestra otros valores, puede que TM Forum haya movido el archivo; el repositorio [TMF622_ProductOrder](https://github.com/tmforum-apis/TMF622_ProductOrder) guarda todas sus versiones.

Ahora haz avanzar el pedido de Carmen tú mismo, y después provoca los problemas que más se repiten.

> **Laboratorio interactivo: Pedido en vivo**
>
> Elige un escenario y avanza el pedido paso a paso. En cada paso se enciende su estado y ves dos pantallas: lo que ve el vendedor (o la web) y lo que recibe Carmen. Prueba primero «Todo sale bien» y después provoca un rechazo de factibilidad, una ONT que la OLT no encuentra el día de la instalación o un crédito que no alcanza.
>
> Se usa en la página: https://aaramirez.github.io/bss/05-el-pedido.html#05-lab-1

## Tipos de pedido: alta, cambio, adicional, mudanza, suspensión y baja

El alta de Carmen es solo el primero de los pedidos de su vida como clienta. Cada vez que algo cambia en lo que tiene contratado, nace un pedido nuevo, y casi todos se pueden describir con la acción de cada línea:

- **Alta** (*new*): todo es `add`. Es el pedido más largo, porque necesita factibilidad, crédito, contrato, visita técnica y activación.
- **Cambio de plan** (*change of plan*): `modify` sobre el producto, con una característica nueva. El caso de ejemplo de toda la biblioteca es el de **Elena Paredes**, vecina de Carmen en la casa 14 de la calle Los Sauces y primera clienta del barrio, que pasa de «Hogar 200» a «Hogar 500» el domingo 15 de noviembre a las 20:30 (pedido `PC-51455`), a mitad de su ciclo, que empieza el día 1. No hace falta visita: el BSS avisa al OSS, y el OSS le manda al **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha) un **CoA** (*Change of Authorization*, cambio de autorización) para pasar de `PLAN-200` a `PLAN-500`. Un CoA cambia una sesión abierta sin cortarla, como cuenta el curso [BNG](https://aaramirez.github.io/bng/06-cambiar-en-caliente.html); el de Elena falla y se resuelve cortando la sesión, que vuelve con el plan nuevo, como muestra [Automatizar el BNG](https://aaramirez.github.io/automatizacion-del-bng/temario.html). Lo que sí cambia es la factura, que tiene que **prorratear** los dos precios (capítulo 7).
- **Servicio adicional** (*add-on*): `add` de un producto nuevo y `noChange` sobre el que ya existe. Si Carmen sumara una IP fija por US$10, su Internet no cambiaría; aparecería una línea nueva que el OSS cumple asignando una dirección.
- **Mudanza** (*move*): para el BSS es un `modify` del mismo producto, al que le cambia la dirección; para el OSS son dos órdenes, un alta en la dirección nueva y una baja en la vieja. Un año después, Carmen se muda al barrio Los Pinos, que atiende la `OLT-SUR-1`, y se lleva su número. Hay factibilidad en la dirección nueva, visita técnica y, a veces, un cargo por traslado, pero no hay crédito nuevo ni contrato nuevo, y su permanencia ya se cumplió.
- **Suspensión voluntaria** (*voluntary suspension*): `modify` que lleva el producto a `suspended`. Un cliente que se va unos meses fuera del país pide no pagar mientras tanto, y el operador conserva sus recursos para que vuelva sin instalar de nuevo. Muchos operadores la permiten por un tiempo máximo al año y con un cargo reducido; no hay que confundirla con la suspensión por falta de pago, que decide la cobranza (capítulo 10).
- **Baja** (*cease*): `delete`. Parece la más simple y es la que más cosas deja pendientes: calcular si hay penalidad por permanencia, emitir la factura final prorrateada, pedir la devolución de la ONT y avisarle al OSS que libere todo.

*Diagrama: **Qué lleva cada tipo de pedido.** Una tabla: las filas son los seis tipos de pedido y las columnas, lo que cada uno necesita. La acción de la TMF622 (agregar, modificar o quitar), si pide factibilidad, si pide crédito, si necesita visita técnica, si toca el contrato y qué le pasa a la factura. Un punto lleno quiere decir «sí, siempre»; uno vacío, «a veces», y un guion, «no hace falta». Se ve de un vistazo que el alta es la fila más llena, que el cambio de plan casi no toca nada fuera de la factura y que la mudanza se parece a un alta del lado de la red y a un cambio del lado del contrato.* ([ver el diagrama](https://aaramirez.github.io/bss/05-el-pedido.html#05-diagrama-3))

Elige un tipo de pedido y mira qué pasos aparecen y cuáles desaparecen.

> **Laboratorio interactivo: Tipos de pedido**
>
> Elige alta, cambio de plan, servicio adicional, mudanza, suspensión voluntaria o baja. Verás la lista completa de pasos posibles: los que este pedido necesita se encienden con una explicación y los que no, se apagan. Debajo, las líneas que el pedido manda, con su acción, y lo que cambia en la factura.
>

>
> Se usa en la página: https://aaramirez.github.io/bss/05-el-pedido.html#05-lab-2

## Descomponer: del producto vendido a los servicios que pide

Con el pedido aceptado, el gestor de pedidos tiene que repartir el trabajo. Esa operación se llama **descomponer** (*decompose*): partir cada línea del pedido en las piezas que le tocan a cada sistema. Para el pedido de Carmen, el reparto es este:

- **Al OSS**, una **orden de servicio** (*service order*), por la **TMF641** (*Service Ordering*), con los servicios que la red tiene que entregar: un Internet de 500/250 y una línea de voz. Sin precios, sin promoción, sin permanencia, sin cliente con nombre y apellido: solo qué servicio, en qué dirección y con qué características. El OSS la acepta y le pone su propio número, `OS-77120`, pero guarda el `PC-48213` como referencia externa, para que cualquiera pueda ir de un sistema al otro.
- **A la facturación**, los **cargos** (*charges*) que nacerán cuando el producto se active: US$45 y US$7 al mes, el descuento del 25 % con fecha de fin, la instalación bonificada y la cuenta `CF-48214` a la que se cargan, en el ciclo del día 8.
- **Al inventario de productos**, los dos productos de Carmen, en `pendingActive`, con la permanencia de 12 meses y la ONT en comodato registrada como parte de lo contratado.
- **Al CRM**, la interacción: «compró por la web el miércoles a las 20:04», visible para cualquier agente.

*Diagrama: **Descomponer el pedido PC-48213.** A la izquierda, el pedido con sus líneas, tal como lo armó Carmen: Hogar 500, + Voz, la promoción, la instalación, la ONT en comodato y la permanencia. A la derecha, cuatro destinos: el OSS (en azul) recibe solo dos servicios, Internet 500/250 y la línea de voz, en la orden OS-77120; la facturación recibe los cargos y el descuento con su fecha de fin; el inventario de productos guarda los dos productos con su plazo, y el CRM, la interacción. Las líneas muestran adónde va cada pieza. Lo que nunca cruza al OSS está marcado: el precio, la promoción y la permanencia. Lo que nunca vuelve al BSS, también: el puerto, la VLAN (*Virtual LAN*, la etiqueta que separa el tráfico de cada servicio) y la serie de la ONT.* ([ver el diagrama](https://aaramirez.github.io/bss/05-el-pedido.html#05-diagrama-4))

La regla que ordena el reparto es la misma de todo el curso: **el BSS habla de productos y el OSS, de servicios.** El BSS no sabe ni debe saber en qué puerto quedó Carmen. Si mañana Fibra Ejemplo cambia de marca de OLT, el pedido que manda la web no cambia en nada; cambia la receta con la que el OSS convierte «Internet 500/250» en configuraciones. El curso OSS sigue ese viaje técnico paso a paso, desde la orden `OS-77120` hasta el técnico en la casa 214, y el capítulo 38 de «Cómo funciona un telco», [«El orquestador»](https://aaramirez.github.io/telco/38-el-orquestador.html), lo resume.

Hay una excepción aparente: la ONT. Carmen no la compra, pero el BSS necesita saber que se la prestaron, porque si se da de baja sin devolverla hay que cobrarle US$60. Lo que el BSS guarda es la obligación («una ONT en comodato»); qué ONT es exactamente, la `EJMP0002D214`, lo sabe el inventario del OSS, que se lo puede contar al BSS cuando haga falta.

La vuelta también importa. Mientras el OSS trabaja, le manda al BSS **eventos** (*events*), mensajes cortos que dicen «esto cambió»: la orden pasó a en curso, se agendó la instalación, salió el técnico, el servicio está activo. El gestor de pedidos escucha esos eventos y hace tres cosas con cada uno: actualiza el estado del pedido, le avisa a Carmen y, con el último, activa los productos para que empiece el cobro. Si ese último evento se pierde, Carmen navega gratis; si llega sin que la red esté lista, Carmen paga sin navegar. La sección siguiente cuenta cómo se encuentran.

## Pedidos trabados: rechazos, bandejas manuales y reprocesos

La mayoría de los pedidos pasa de punta a punta sin que nadie los toque. Al porcentaje que lo logra se le llama **flujo directo** (*flow-through*), y subirlo es una de las metas de cualquier operador. Los demás se traban de tres maneras.

**Rechazos.** El pedido no pasa una validación y queda `rejected` sin haber hecho nada: dirección sin cobertura, documento que no coincide, una promoción que ese cliente ya usó. Un rechazo es barato si se explica bien y caro si no: un vendedor que solo ve «Error 422» vuelve a intentar lo mismo cinco veces, y el cliente se va.

**Bandejas manuales.** Algunos pedidos no se pueden decidir solos y caen a una **bandeja** (*queue*, cola) donde una persona los revisa. Del lado del BSS, las causas típicas son un crédito que quedó en zona gris, un documento ilegible, un descuento que pide aprobación o una dirección que no está en el catálogo de direcciones. Del lado del OSS, la orden de servicio se puede detener (el puerto apartado resultó ocupado en la calle, la ONT no aparece en la OLT) y el pedido comercial pasa a `held` mientras tanto. En los dos casos la regla es la misma: cada pedido que cae debe llegar con el paso en que se detuvo, el motivo con un código de una lista fija y las acciones posibles.

**Reprocesos.** Un pedido trabado se puede reintentar, corregir o cancelar. El reintento tiene una trampa: si la web mandó el pedido, se cortó la conexión antes de la respuesta y la web lo vuelve a mandar, el gestor no debe crear dos pedidos ni dos órdenes. Para eso cada envío lleva una referencia única, y un pedido que llega dos veces con la misma referencia devuelve el que ya existe. Lo mismo vale para la orden que el BSS manda al OSS con el `PC-48213`.

Hay una cuarta forma, la más peligrosa porque no se ve: el **pedido huérfano**, que quedó en un estado en un sistema y en otro estado en el otro. El OSS completó la orden, pero el evento nunca llegó y el pedido sigue «en curso» en el BSS: el cliente navega y no se le cobra. O al revés: el pedido se marcó completado a mano para «destrabarlo», pero la red nunca se activó. Ninguno de los dos casos genera una alarma. Se encuentran **cruzando listas**: los pedidos en curso con más de N días contra el estado de sus órdenes en el OSS, y los productos activos contra los servicios activos en la red. Es la técnica del aseguramiento de ingresos, que el capítulo 11 desarrolla.

> **Un caso real.** Un operador FTTH de la región medía cada mes cuántos pedidos de alta seguían abiertos con más de diez días. El número crecía, y la primera reacción fue pedir más técnicos. Cuando alguien abrió la lista, apareció otra cosa: más de la mitad de esos pedidos ya tenían el servicio funcionando. El OSS había completado la orden, pero el evento de cierre fallaba cuando el pedido tenía una línea de voz, por un campo que la integración no sabía leer. Esos clientes navegaban sin factura desde hacía semanas, y algunos ya habían llamado para preguntar por qué no les llegaba. La corrección tuvo tres partes: arreglar el campo, cobrar desde la fecha real de activación (con un aviso y un descuento a los afectados) y agregar un cruce diario entre pedidos abiertos y órdenes completadas.

## Contrato, permanencia y seguimiento para el cliente

Cuando Carmen aceptó, firmó un **contrato** (*agreement*): las condiciones del servicio, el precio, la promoción con su fecha de fin, la permanencia y lo que pasa con la ONT. En la web, «firmar» es marcar una casilla y apretar un botón, y el sistema guarda la versión exacta del contrato que Carmen vio, la fecha y la hora, porque si un día hay un reclamo, esa es la prueba de lo que se acordó.

La **permanencia** (*minimum term*) es el plazo mínimo que el cliente se compromete a quedarse a cambio de un beneficio. En Fibra Ejemplo son 12 meses, y el beneficio es la instalación gratis por la web. Si el cliente se va antes, paga la parte de la instalación que no alcanzó a «devolver»: US$40 × meses que faltan ÷ 12 (al quinto mes, US$40 × 7 ÷ 12 = US$23,33). Carmen se da de baja después del año: su penalidad es cero. El pedido de baja es el que hace esa cuenta, y la hace con el plazo que quedó guardado en el pedido de alta; si el plazo hubiera quedado como un comentario de texto, alguien la haría a mano, y a veces mal.

En el mismo lugar vive la **fecha de fin de la promoción**: si se pierde, el 25 % de Carmen sigue para siempre y nadie reclama, una de las fugas de ingresos más comunes del capítulo 11.

El **seguimiento** es lo que el cliente ve mientras el pedido avanza. Cada evento del OSS se convierte en un aviso con nombre de negocio. Así le llegaron a Carmen:

| Cuándo | Evento | Lo que recibe Carmen |
|---|---|---|
| Miércoles 20:05 | Pedido aceptado | Correo con el número `PC-48213`, el resumen del contrato y la promoción |
| Miércoles 20:05 | Instalación agendada | **SMS** (*Short Message Service*, mensaje de texto): «Te visitamos el viernes entre las 9 y las 12» |
| Viernes 9:50 | Técnico en camino | SMS con el nombre de Jorge y la hora estimada de llegada |
| Viernes 11:05 | Servicio activo | Correo de bienvenida, con la fecha de su primera factura, el 8 de diciembre |

El jueves, Carmen llamó para confirmar la visita. El agente de atención que la atendió abrió su ficha en el CRM, vio esa misma línea de tiempo y le contestó en diez segundos. Con solo «en proceso» en la pantalla, la llamada habría durado diez minutos y terminado en un reclamo. Los canales por donde llegan esas llamadas los explica el curso [Cómo funciona un call center](https://aaramirez.github.io/call-center/temario.html).

> **En la práctica.** Si trabajas en ventas, elige la dirección del buscador en lugar de escribirla y revisa la factibilidad antes de prometer una fecha. Si trabajas en atención, pide ver el estado del pedido y sus avisos, no solo «en proceso», y fíjate si el pedido está retenido: es la próxima llamada. Si trabajas en finanzas, el dato que más importa del pedido es la fecha en que el producto pasa a activo, porque desde ahí se cobra; y la lista de pedidos abiertos con el servicio ya funcionando es dinero que se está perdiendo.

Lo que te llevas de este capítulo: **un pedido completo y validado en la venta ahorra visitas fallidas y reclamos semanas después.**

### Pruébate

- **¿Qué diferencia hay entre el pedido `PC-48213` y la orden `OS-77120`?**
  Respuesta: El pedido comercial es del BSS: lo que Carmen compró, con precio, promoción, permanencia, cliente y cuenta. La orden de servicio es lo que el BSS le pide al OSS: los servicios que la red tiene que entregar (Internet 500/250 y voz), sin precios ni condiciones comerciales.
- **¿Por qué la factibilidad se pregunta dos veces en la web?**
  Respuesta: Una al escribir la dirección, para mostrar solo los planes posibles, y otra justo antes de confirmar, porque entre las dos otra venta pudo tomar el último puerto libre.
- **El pedido de Carmen tiene Internet activo y la voz sin terminar. ¿En qué estado queda?**
  Respuesta: En `partial` (parcial) si termina así, o sigue en curso mientras la voz se resuelve. Lo importante es que el producto de Internet puede pasar a activo y empezar a cobrarse aunque la voz no.
- **Para el BSS, ¿qué acción lleva una mudanza y qué ve el OSS?**
  Respuesta: Para el BSS es un `modify` del mismo producto, al que le cambia la dirección. Para el OSS son dos órdenes: un alta en la dirección nueva y una baja en la vieja.
- **Un cliente con permanencia de 12 meses se va al quinto mes. ¿Cuánto paga por la instalación regalada?**
  Respuesta: US$40 × 7 / 12 = US$23,33, porque le faltaban 7 meses.
- **¿Qué es un pedido huérfano y cómo se encuentra?**
  Respuesta: Un pedido que quedó en un estado en el BSS y en otro en el OSS (por ejemplo, en curso en el BSS y completado en el OSS). No genera alarmas: se encuentra cruzando las listas de los dos sistemas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un buró de crédito, qué datos guarda de las personas y qué ley lo regula en tu país?
   Pista: busca «central de riesgo crediticio» y el nombre de tu país.
2. ¿Qué hace válida una firma electrónica simple frente a una firma electrónica avanzada o cualificada?
   Pista: busca «firma electrónica avanzada» y la ley de tu país.
3. ¿Qué dice la ley de tu país sobre el derecho a arrepentirse de una compra a distancia, y se aplica a un contrato de Internet?
   Pista: busca «derecho de retracto» o «derecho de desistimiento».
4. ¿Qué significan los códigos HTTP 201, 400, 409 y 422, y cuál conviene devolver cuando un pedido llega dos veces?
   Pista: busca «códigos de estado HTTP» en la documentación de MDN.
5. ¿Qué es OpenAPI (antes Swagger) y por qué TM Forum publica sus APIs en ese formato?
   Pista: busca «OpenAPI Specification».

### Para saber más

- [TMF622 Product Ordering: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF622_ProductOrder) · norma
- [TMF679 Product Offering Qualification: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF679_ProductOfferingQualification) · norma
- [BSS: del producto a la factura, capítulo 34 de Cómo funciona un telco](https://aaramirez.github.io/telco/34-bss.html) · lectura
- [Cambio de plan, capítulo 43 de Cómo funciona un telco](https://aaramirez.github.io/telco/43-cambio-de-plan.html) · lectura
- [OSS: los sistemas que operan la red, el curso que sigue la orden por la red](https://aaramirez.github.io/oss/temario.html) · curso
