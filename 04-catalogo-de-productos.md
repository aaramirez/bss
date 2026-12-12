---
titulo: "El catálogo de productos: lo que se vende y cómo se arma"
curso: "BSS: los sistemas del negocio del operador"
posicion: "Capítulo 04 de 13"
url: https://aaramirez.github.io/bss/04-catalogo-de-productos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El catálogo de productos: lo que se vende y cómo se arma

*La oferta que compró Carmen («Hogar 500 + Voz» a US$52, US$39 los tres primeros meses en la web, instalación gratis y doce meses de permanencia) no está escrita en ningún programa: está armada en el catálogo con piezas reutilizables. Este capítulo desarma esa oferta pieza por pieza y muestra por qué un buen catálogo convierte un plan nuevo en configuración y no en un proyecto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/04-catalogo-de-productos.html.

A fines de noviembre, el equipo de mercadeo de Fibra Ejemplo decide lanzar una promoción para diciembre: en la web, 25 % de descuento los tres primeros meses e instalación gratis, con doce meses de permanencia. La reunión dura una hora. La promoción sale a la web el lunes 1 de diciembre, y el miércoles 3, a las ocho de la noche, Carmen Díaz la compra desde el sofá de su casa.

Entre la reunión y la compra nadie escribió una línea de código. Alguien de mercadeo entró al **catálogo de productos** (*product catalog*), creó una oferta nueva reutilizando piezas que ya existían, le puso un precio, una fecha de inicio y una de fin, la probó con una factura de muestra y la publicó. La web, el centro de llamadas, la tienda, el sistema de pedidos y la facturación la leyeron del catálogo, cada uno a su manera.

Eso es lo que hace un buen catálogo: separar **lo que se vende** de **cómo se programa**. Este capítulo lo abre por dentro con la oferta de Carmen como ejemplo: qué es una especificación y qué es una oferta, cómo se guardan los precios, cómo se arman los paquetes, qué reglas deciden quién puede comprar qué, cómo se escriben las promociones, qué pasa con los planes viejos y cuánto tarda lanzar un plan nuevo.

## Especificación de producto y oferta comercial: el qué y el cómo se vende

> **Imagínalo así.** Piensa en una concesionaria de autos. El fabricante define el **modelo**: motor, número de puertas, consumo, colores posibles. Esa es la ficha técnica, y cambia poco. La concesionaria pone en la vitrina una **oferta** de ese modelo: la versión con aire acondicionado, a tal precio, con tal financiamiento, con el bono de diciembre y la garantía de tres años. El mismo modelo puede estar en tres ofertas a la vez (una para empresas, una de fin de año, una de liquidación) sin que el auto cambie en nada. Y una oferta nueva no exige fabricar otro auto: exige otro cartel.

El catálogo de un operador separa esas dos cosas:

- La **especificación de producto** (*product specification*) es el modelo: qué es la cosa que se vende y qué **características** (*characteristics*) tiene. Fibra Ejemplo tiene, entre otras, la especificación «Internet residencial por fibra», con una característica «velocidad» que puede valer 200/100, 500/250 o 1.000/500 Mbps, y la especificación «Línea fija», con su número y sus llamadas.
- La **oferta de producto** (*product offering*) es el cartel de la vitrina: lo que se vende, con nombre comercial, precio, condiciones, canales y fechas. «Hogar 500» es una oferta que usa la especificación de Internet con la velocidad fijada en 500/250. «Hogar 500 + Voz» es otra que usa las dos especificaciones.

Una especificación puede tener muchas ofertas. «Hogar 500 + Voz» se vende en la tienda a US$52 por mes con instalación de US$40, y en la web de diciembre con 25 % de descuento los tres primeros meses e instalación gratis. Para la especificación (y para la red, como verás más adelante) son idénticas; para el precio, la factura y el cliente, no. Por eso Fibra Ejemplo tiene una oferta para cada canal: «Hogar 500 + Voz» y «Hogar 500 + Voz (web)», que reutilizan la misma especificación.

*Diagrama: **Especificación, oferta y precio en el catálogo de Fibra Ejemplo.** Tres columnas, de izquierda a derecha. A la izquierda, en violeta, las dos especificaciones: «Internet residencial por fibra», con su característica velocidad (200, 500 o 1.000), y «Línea fija». En el centro, en naranja, las ofertas que se arman con ellas: «Hogar 200», «Hogar 500», «Hogar 1000», «Hogar 500 + Voz» y «Hogar 500 + Voz (web)»; las líneas muestran qué especificación usa cada una. A la derecha, en verde, los precios que cuelgan de la oferta web: un cargo recurrente de US$52, una alteración de −25 % por tres meses, un cargo único de instalación de US$40 con una alteración de −100 % y una permanencia de doce meses. La oferta que compró Carmen está marcada.* ([ver el diagrama](https://aaramirez.github.io/bss/04-catalogo-de-productos.html#04-diagrama-1))

Las ofertas se ordenan además en **categorías** (*categories*), como «Internet hogar», «Internet empresas» o «Servicios adicionales», que la web usa para armar sus menús, y se publican por **canal** (*channel*): la web, la app, la tienda, el centro de llamadas o los vendedores a domicilio. Una oferta que solo existe en un canal es la forma más simple de tener precios distintos sin confundir a nadie.

La industria escribió este modelo en su interfaz pública de catálogo, la **TMF620** (*Product Catalog Management*) de TM Forum, la asociación que presenta el [capítulo 2](https://aaramirez.github.io/bss/02-tm-forum.html). En ella, una oferta se ve más o menos así, resumida (los identificadores son de ejemplo):

```
{
  "id": "hogar-500-voz-web",
  "name": "Hogar 500 + Voz (web)",
  "lifecycleStatus": "Launched",
  "isBundle": true,
  "validFor": { "startDateTime": "2025-12-01T00:00:00", "endDateTime": "2025-12-31T23:59:59" },
  "channel": [ { "name": "web" } ],
  "category": [ { "name": "Internet hogar" } ],
  "bundledProductOffering": [ { "name": "Hogar 500" }, { "name": "Voz" } ],
  "productOfferingPrice": [
    { "name": "Mensualidad" },
    { "name": "Descuento web 25 % por 3 meses" },
    { "name": "Instalación" },
    { "name": "Instalación gratis en la web" }
  ],
  "productOfferingTerm": [ { "name": "Permanencia", "duration": { "amount": 12, "units": "month" } } ]
}
```

No hace falta leerlo todo. Basta con ver que cada idea de este capítulo tiene su campo: el estado de la oferta (`lifecycleStatus`), sus fechas de venta (`validFor`), sus canales, si es un paquete y de qué (`isBundle` y `bundledProductOffering`), sus precios (`productOfferingPrice`) y su permanencia (`productOfferingTerm`).

## Precios: cargos únicos, recurrentes y por uso

El precio de una oferta casi nunca es un número. Es un conjunto de **cargos** (*charges*) de tres tipos, que el catálogo guarda por separado porque cada uno se factura distinto:

- El **cargo único** (*one-time charge*) se cobra una vez, cuando pasa algo: la instalación, un cambio de domicilio, un equipo no devuelto, como la **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo donde termina la fibra en la casa.
- El **cargo recurrente** (*recurring charge*) se cobra cada período mientras el servicio está activo: la mensualidad del plan. Lleva su período (mensual, en Fibra Ejemplo) y si se cobra por adelantado o por mes vencido.
- El **cargo por uso** (*usage charge*) depende de lo consumido: los minutos de voz a celulares, la larga distancia, el tráfico de un enlace de empresa por encima de lo contratado. Lleva su unidad (minuto, gigabyte) y su tarifa.

Encima de los cargos van las **alteraciones de precio** (*price alterations*): descuentos, bonificaciones y recargos que cambian un cargo durante un tiempo o bajo una condición. Separarlas del precio base es lo que permite que la promoción termine sola: el cargo recurrente sigue siendo US$52, y lo que vence a los tres meses es la alteración de −25 %.

La oferta de Carmen, desarmada, queda así:

| Pieza | Tipo | Valor | Cuándo se cobra |
|---|---|---|---|
| Mensualidad «Hogar 500» | Recurrente | US$45 | Cada mes, por adelantado |
| Mensualidad « + Voz» | Recurrente | US$7 | Cada mes, por adelantado |
| Descuento web | Alteración | −25 % sobre los dos cargos | Los tres primeros meses |
| Instalación | Único | US$40 | Al activar |
| Instalación gratis en la web | Alteración | −100 % sobre la instalación | Al activar |
| Llamadas a fijos locales | Uso | Incluidas | — |
| Llamadas a celulares | Uso | US$0,05 por minuto | Por mes vencido |
| Larga distancia nacional | Uso | US$0,03 por minuto | Por mes vencido |
| ONT no devuelta | Único, condicional | US$60 | Solo si en la baja no la devuelve |
| Salida anticipada | Único, condicional | US$40 × meses que faltan ÷ 12 | Solo si se va antes de los 12 meses |

Todos los precios son de ejemplo y **llevan el impuesto incluido** (el de ejemplo de este curso es del 15 %), como exige la ley en muchos países de la región para lo que se anuncia al público. El catálogo guarda el precio final; qué parte de él es impuesto lo calcula la facturación con las reglas del país, que cambian más seguido que los planes y que el operador no decide (capítulo 7).

*Diagrama: **El primer año de Carmen, cargo por cargo.** Doce columnas, una por mes de servicio, del primero al duodécimo (sin los tres días prorrateados de la primera factura, que explica el capítulo 7). Cada columna apila los cargos de ese mes con un color por tipo: en azul, el cargo recurrente (US$39 los tres primeros meses, con el descuento, y US$52 desde el cuarto); en rosado y punteado, el cargo único de instalación del primer mes, tachado porque la alteración lo deja en cero; en verde, una franja delgada de cargos por uso de voz, que llega un mes después. Arriba de cada columna, el total con el impuesto incluido y sin uso. A la derecha, la suma del año: US$585 de cargos recurrentes, US$79 de beneficio que la promoción le regaló (US$39 de descuento y US$40 de instalación).* ([ver el diagrama](https://aaramirez.github.io/bss/04-catalogo-de-productos.html#04-diagrama-2))

¿Quién lee estos precios? Tres sistemas distintos, y por eso viven en un solo lugar. La web y el pedido los leen para mostrar lo que el cliente va a pagar. La **tarificación** (*rating*) lee los cargos por uso para ponerle precio a cada llamada (capítulo 6). Y la facturación lee los recurrentes, los únicos y las alteraciones para armar cada factura (capítulo 7). Si cada uno tuviera su propia copia de la lista de precios, bastaría con que alguien olvidara actualizar una para que la web prometa un precio y la factura cobre otro.

## Paquetes y convergencia: Internet, TV y voz en una sola oferta

Un **paquete** (*bundle*) es una oferta hecha de otras ofertas. «Hogar 500 + Voz» es el paquete más simple de Fibra Ejemplo: junta el Internet y la línea fija. Cuando un paquete junta servicios de tecnologías distintas (Internet fijo, televisión, telefonía fija, telefonía móvil), la industria habla de **convergencia** (*convergence*), y a esos paquetes los suele llamar *double play*, *triple play* o *quad play* según cuántos servicios juntan.

¿Para qué sirve un paquete si se puede comprar cada cosa por separado? Para el cliente, una sola factura y a veces un precio mejor. Para el operador, menos bajas: a un cliente con tres servicios le cuesta mucho más irse que a uno con uno. Por eso los paquetes suelen llevar un **descuento por paquete** (*bundle discount*): el total es menor que la suma de las partes. En Fibra Ejemplo, «Hogar 500 + Voz» cuesta exactamente la suma, US$45 + US$7, porque la línea fija ya es barata; un operador que vende también televisión o móvil suele premiar con un descuento al que junta más servicios.

En el catálogo, un paquete declara tres cosas:

- **Sus componentes**, y cuáles son obligatorios y cuáles opcionales. En «Hogar 500 + Voz», los dos son obligatorios. En un paquete de televisión, los canales premium serían opcionales, con un mínimo y un máximo.
- **Su precio**: la suma de los componentes, un precio propio del paquete o la suma menos un descuento.
- **Qué pasa si se rompe**: si el cliente da de baja un componente obligatorio, ¿pierde el descuento?, ¿pasa a otra oferta?, ¿hay penalidad? Esta regla es la que más llamadas genera y la que más se olvida escribir.

*Diagrama: **Un paquete por dentro.** Arriba, la oferta de paquete «Hogar 500 + Voz (web)» con su permanencia y su promoción. Debajo, sus dos componentes obligatorios, cada uno una oferta con su precio: «Hogar 500» (US$45) y «Voz» (US$7, con sus cargos por uso). Cada componente apunta a su especificación, y cada especificación al servicio técnico que el OSS (*Operations Support Systems*, los sistemas que operan la red) sabe configurar (Internet 500/250 y telefonía fija). A la derecha, la regla de ruptura: si Carmen da de baja la voz, el paquete se convierte en «Hogar 500» y la promoción sigue sobre lo que queda.* ([ver el diagrama](https://aaramirez.github.io/bss/04-catalogo-de-productos.html#04-diagrama-3))

Una advertencia que vale para todo el capítulo: un paquete no es una suma de servicios técnicos. Para la red, «Hogar 500 + Voz» son un servicio de Internet y uno de telefonía que comparten la misma fibra y la misma ONT; para el catálogo, es una oferta con un precio, una permanencia y una regla de ruptura. Las dos miradas existen a la vez y cada una tiene su dueño.

## Reglas de elegibilidad y compatibilidad: quién puede comprar qué y con qué

No todas las ofertas se le pueden vender a todos. El catálogo guarda dos familias de reglas.

Las **reglas de elegibilidad** (*eligibility rules*) dicen **quién** puede comprar una oferta:

- **Dónde**: solo en direcciones con cobertura de fibra y con puertos libres. Esto no lo sabe el catálogo: se lo pregunta al OSS, los sistemas que operan la red; a esa pregunta se le dice **factibilidad** (*feasibility*).
- **Quién**: «Hogar 500» es para hogares; los enlaces de empresa, para clientes con número fiscal de empresa.
- **Por dónde**: «Hogar 500 + Voz (web)» solo se vende en la web.
- **En qué situación**: un cliente con una factura vencida no puede subir de plan hasta pagar; un cliente en riesgo alto de crédito solo puede comprar prepago (capítulo 3).
- **Cuándo**: la oferta web solo del 1 al 31 de diciembre.

Las **reglas de compatibilidad** (*compatibility rules*) dicen **con qué** se puede combinar:

- **Dependencia**: la IP fija solo se vende sobre un plan de Internet postpago; la voz requiere el Internet, porque viaja por la misma ONT.
- **Exclusión**: un servicio de Internet tiene un solo plan a la vez; no se puede tener «Hogar 200» y «Hogar 500» en la misma casa.
- **Incompatibilidad**: la IP fija no se vende con el plan prepago, porque el prepago se corta solo cuando se acaba el saldo y la IP fija se usa para servicios que no pueden caerse.

Antes de mostrarle ofertas a un cliente, el canal le pregunta al catálogo «¿qué puede comprar esta persona, en esta dirección, por este canal, hoy?». A esa pregunta se le dice **calificación de la oferta** (*product offering qualification*), y TM Forum tiene una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones: la puerta por la que un programa le pide algo a otro) para ella, la TMF679. La respuesta es la lista de ofertas que pasan todas las reglas, a veces con el motivo de las que no pasan.

*Diagrama: **Qué puede comprar Carmen: la calificación de la oferta, mensaje por mensaje.** Cuatro participantes: la web, el catálogo, el OSS y el CRM (*Customer Relationship Management*, el sistema con los datos de cada cliente). El tiempo corre hacia abajo. En la pregunta (①), la web le pide al catálogo las ofertas para la casa 214 de Las Acacias, canal web, hoy. En las consultas (② a ⑤), el catálogo le pregunta al OSS si hay factibilidad en esa dirección y recibe «fibra GPON, puertos libres, hasta 1.000 megas» (GPON, *Gigabit-capable Passive Optical Network*, es la tecnología de la red de fibra); y le pregunta al CRM si la persona tiene deuda o restricciones y recibe «sin deuda». En las reglas (⑥), el catálogo aplica sus reglas: descarta las ofertas de tienda y de empresa y la IP fija sola. En la respuesta (⑦), devuelve la lista de ofertas que pasan todas las reglas, con «Hogar 500 + Voz (web)» entre ellas. A la derecha, las fases y cuánto tardan: menos de un segundo en total.* ([ver el diagrama](https://aaramirez.github.io/bss/04-catalogo-de-productos.html#04-diagrama-4))

Las reglas tienen un costo escondido: cada regla nueva es una condición más que hay que probar y que puede chocar con otra. Por eso un buen catálogo las escribe **una vez**, en un lugar, en lugar de repetirlas en la web, en la app y en el sistema de los vendedores. Si la regla «IP fija solo en postpago» está en tres lugares, el día que cambie se actualizará en dos.

## Promociones, descuentos y permanencia, siempre con fecha de fin

Una **promoción** (*promotion*) es un beneficio temporal que se suma a una oferta: un descuento, un mes gratis, la instalación sin costo, más velocidad por un tiempo. TM Forum tiene una API propia para ellas, la TMF671. La promoción de diciembre tiene **dos fechas distintas**, y confundirlas es el error más caro de este capítulo:

- **La fecha de venta**: hasta cuándo se puede contratar la promoción. La de diciembre se vende del 1 al 31 de diciembre. El 1 de enero desaparece de la web.
- **La duración del beneficio**: cuánto dura para cada cliente que la contrató. Para Carmen, tres meses desde su alta: sus facturas de diciembre, enero y febrero llevan el descuento, y la de marzo ya cobra US$52.

Una promoción sin la primera fecha se sigue vendiendo para siempre. Una sin la segunda le da el descuento al cliente para siempre: es el **descuento eterno** (*perpetual discount*), una de las fugas de ingresos más comunes, que el [capítulo 11](https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html) persigue. Por eso la regla de Fibra Ejemplo es simple: **ninguna promoción se guarda sin las dos fechas.**

La **permanencia** (*minimum term* o *commitment*) es el compromiso del cliente de quedarse un tiempo mínimo a cambio de un beneficio. En la oferta web, Carmen se compromete a doce meses porque le regalaron una instalación de US$40. Si se va antes, paga la parte proporcional de lo que le regalaron: **US$40 × meses que faltan ÷ 12**. Si se fuera después de cinco meses, faltarían siete: US$40 × 7 ÷ 12 = US$23,33. Si se fuera en el mes doce, nada. La penalidad baja mes a mes porque el beneficio se va «pagando» con el tiempo. Cada país regula cuánto puede durar una permanencia y cómo se calcula la salida; el ejemplo es de Fibra Ejemplo, no de ninguna ley.

> **En la práctica.** Cuando una promoción se diseña, la pregunta que casi nadie hace es la del día después: ¿qué ve el cliente en la cuarta factura? Si el precio sube de US$39 a US$52 sin aviso, una parte de los clientes llama y otra se va. Muchos operadores avisan un mes antes («desde tu próxima factura, tu plan vuelve a su precio normal de US$52») y aprovechan para ofrecer algo. El aviso no es una cortesía: es parte del diseño de la promoción, y en algunos países es obligatorio.

Combina las piezas y mira qué oferta sale y con qué reglas choca.

> **Laboratorio interactivo: Diseña un plan**
>
> Elige la velocidad, el precio mensual, si lleva voz, la permanencia, el descuento, cuántos meses dura, si la instalación es gratis y si la promoción tiene fecha de fin. Mira la oferta que resulta, lo que paga un cliente mes a mes en su primer año y las reglas del catálogo con las que choca. Empieza por la oferta de Carmen, que pasa todas, y rompe una regla por vez.
>
> Reglas de ejemplo de Fibra Ejemplo. Catálogo vigente: Hogar 200 a US$30, Hogar 500 a US$45 y Hogar 1000 a US$65; las velocidades que la red sabe configurar son 200, 500 y 1.000. Precios con el impuesto de ejemplo del 15 % incluido.
>
> Se usa en la página: https://aaramirez.github.io/bss/04-catalogo-de-productos.html#04-lab-1

### Práctica (en el navegador): Desarma una oferta real

Vas a leer la página de planes de un operador de tu país con los ojos del catálogo. Solo se lee: no hace falta registrarse ni contratar nada.

1. Abre la página de planes de Internet hogar de cualquier operador de tu país y elige un plan con promoción.
2. Busca la **letra chica** (a veces dice «términos y condiciones», «condiciones de la promoción» o «ver más») y anota: el precio base, el precio con promoción, cuántos meses dura el descuento, hasta qué fecha se puede contratar, si hay instalación y cuánto cuesta, y si hay permanencia y qué pasa si te vas antes.
3. Clasifica cada dato como cargo recurrente, cargo único, cargo por uso, alteración de precio o permanencia.
4. Busca una regla de elegibilidad (zona, canal, tipo de cliente) y una de compatibilidad (qué no se puede combinar con qué).

**Qué observar:** casi siempre encontrarás las dos fechas de este capítulo, la de venta («válido para contrataciones hasta el…») y la duración del beneficio («los primeros tres meses»). Si alguna falta, la promoción está mal escrita o la página no la muestra. También verás que el precio publicado casi nunca es lo que se paga el primer mes, por la instalación, el prorrateo o los impuestos, y por qué la primera factura genera tantas llamadas. Las condiciones y los nombres cambian de un país a otro y de un operador a otro.

## Versiones y ciclo de vida: lanzar, vender, dejar de vender y los planes viejos

Las ofertas nacen, se venden, dejan de venderse y, mucho después, desaparecen. El catálogo lleva ese recorrido en el **estado de ciclo de vida** (*lifecycle status*) de cada oferta. Los nombres cambian de un sistema a otro, pero las etapas son estas:

1. **En diseño**: mercadeo la arma; nadie la ve fuera del catálogo.
2. **En prueba**: se simula su venta y se emite una factura de muestra; los canales todavía no la muestran.
3. **Lanzada** (*launched*): está a la venta en los canales elegidos, dentro de sus fechas.
4. **Retirada de la venta** (*retired*): ya no se vende a clientes nuevos, pero los que la tienen la conservan, con sus precios y sus reglas.
5. **Terminada** (*obsolete*): ya no queda ningún cliente en ella y se puede archivar.

La etapa que da más trabajo es la cuarta, y puede durar años. A los planes que ya no se venden pero siguen teniendo clientes se les dice **planes heredados** (*legacy plans*), y a la práctica de dejar que esos clientes conserven sus condiciones se le dice en inglés *grandfathering*. Cada plan heredado es una oferta más que la facturación sabe cobrar, que la red sabe configurar y que atención sabe explicar. Fibra Ejemplo, por ejemplo, todavía tiene unos 3.000 clientes en «Fibra 50» (50 megas, US$22), que dejó de venderse hace cuatro años, y unos 9.000 en «Fibra 100» (100 megas, US$25), retirado hace dos.

*Diagrama: **El ciclo de vida de una oferta y sus versiones.** Arriba, las cinco etapas como una línea de tiempo: en diseño, en prueba, lanzada, retirada de la venta y terminada; debajo de cada una, quién la ve (nadie, el equipo de pruebas, los canales, solo los clientes que ya la tienen, nadie). En el medio, dos versiones de «Hogar 200»: la versión 1, a US$27, se retira el día que se lanza la versión 2, a US$30; los clientes de la versión 1 siguen en ella (la franja que se angosta con el tiempo, a medida que migran o se van). Abajo, la regla: una versión no pasa a terminada mientras le quede un cliente.* ([ver el diagrama](https://aaramirez.github.io/bss/04-catalogo-de-productos.html#04-diagrama-5))

Las **versiones** (*versions*) son la otra herramienta. Cuando el precio de «Hogar 200» sube de US$27 a US$30, el catálogo no edita la oferta: crea una versión nueva con el precio nuevo y una fecha de inicio, y deja la vieja con su fecha de fin. Las ventas nuevas usan la versión nueva. Los clientes que ya estaban siguen en la vieja hasta que el operador decida migrarlos (y les avise, como pide la ley en muchos países). Así, cualquier factura se puede reconstruir años después: dice qué versión de qué oferta se cobró, con qué precio y desde cuándo.

¿Qué se hace con un plan heredado? Hay cuatro caminos, y cada uno tiene su costo:

- **Dejarlo vivir**: los clientes conservan sus condiciones y el plan se extingue solo con las bajas naturales. No molesta a nadie, pero el catálogo arrastra el plan por años.
- **Migración forzada al precio nuevo**: todos pasan al plan vigente equivalente, con aviso. Ordena el catálogo de un golpe y sube el ingreso, pero algunos clientes se van.
- **Migración forzada al mismo precio**: todos pasan al plan vigente más cercano sin pagar más; por ejemplo, de 100 a 200 megas al mismo precio. Nadie se queja, el catálogo se ordena, pero el ingreso no sube.
- **Invitar a migrar**: se ofrece un beneficio para mudarse por voluntad propia. Lento, pero sin bajas extra.

Prueba los cuatro con los planes de Fibra Ejemplo.

> **Laboratorio interactivo: Planes viejos**
>
> Elige un plan para dejar de vender, o uno de los dos planes heredados de Fibra Ejemplo, y una forma de tratar a sus clientes. Mueve los meses y mira cuántos clientes quedan en el plan viejo, cuántos se fueron, cuánto ingreso representan y cuánto tiempo más el catálogo tiene que seguir sabiendo cobrarlo.
>
> Números de ejemplo: el 1,2 % de los clientes se va cada mes por causas naturales; si se deja vivir el plan, un 0,5 % se cambia solo cada mes; en la migración al precio nuevo, un 10 % extra se va el mes del cambio; en la invitación, un 8 % de los que quedan acepta cada mes y paga el precio viejo seis meses más. El cambio se avisa en el mes 1 y se aplica en el 2.
>
> Se usa en la página: https://aaramirez.github.io/bss/04-catalogo-de-productos.html#04-lab-2

Las mismas ideas están en la interfaz pública de catálogo. Mira los campos que guardan los precios, las permanencias y las versiones.

### Práctica (en la terminal): Mira cómo guarda el catálogo un precio, una permanencia y una versión

Vas a descargar la especificación pública del catálogo de productos de TM Forum (TMF620) y listar los campos de una oferta, de un precio y de una permanencia. Solo descargas un archivo de texto a tu carpeta actual.

```
# Windows (PowerShell)
curl.exe -sL -o tmf620.json https://raw.githubusercontent.com/tmforum-apis/TMF620_ProductCatalog/main/TMF620-ProductCatalog-v4.1.0.swagger.json
(Get-Content tmf620.json -Raw | ConvertFrom-Json).definitions.ProductOffering.properties.PSObject.Properties.Name
(Get-Content tmf620.json -Raw | ConvertFrom-Json).definitions.ProductOfferingPrice.properties.PSObject.Properties.Name
(Get-Content tmf620.json -Raw | ConvertFrom-Json).definitions.ProductOfferingTerm.properties.PSObject.Properties.Name
(Get-Content tmf620.json -Raw | ConvertFrom-Json).definitions.ProductOfferingPrice.properties.priceType.description

# macOS y Linux
curl -sL -o tmf620.json https://raw.githubusercontent.com/tmforum-apis/TMF620_ProductCatalog/main/TMF620-ProductCatalog-v4.1.0.swagger.json
python3 -c "import json; print(list(json.load(open('tmf620.json'))['definitions']['ProductOffering']['properties']))"
python3 -c "import json; print(list(json.load(open('tmf620.json'))['definitions']['ProductOfferingPrice']['properties']))"
python3 -c "import json; print(list(json.load(open('tmf620.json'))['definitions']['ProductOfferingTerm']['properties']))"
python3 -c "import json; print(json.load(open('tmf620.json'))['definitions']['ProductOfferingPrice']['properties']['priceType']['description'])"
```

1. En la oferta (`ProductOffering`) busca `version`, `lifecycleStatus`, `validFor`, `isSellable`, `channel`, `isBundle`, `bundledProductOffering` y `productOfferingTerm`.
2. En el precio (`ProductOfferingPrice`) busca `priceType`, `recurringChargePeriodType`, `recurringChargePeriodLength`, `unitOfMeasure`, `percentage` y `validFor`.
3. En la permanencia (`ProductOfferingTerm`) busca `duration`.
4. Lee la descripción de `priceType`. Borra el archivo al terminar.

**Qué observar:** el precio no es un número sino un objeto con su tipo (`priceType`, que la norma ejemplifica como recurrente, descuento, bonificación o penalidad), su período si es recurrente, su unidad si es por uso y su propio `validFor`: **el precio también tiene fecha de inicio y de fin**, igual que la oferta. El campo `percentage` es el que guarda un descuento como el 25 % de diciembre. La oferta lleva `version` y `lifecycleStatus`, que son las versiones y el ciclo de vida de esta sección. Si los nombres cambian, TM Forum pudo publicar una versión nueva de la API; esta sigue en el mismo repositorio.

## Del producto comercial al servicio técnico

El catálogo de productos dice **qué se vende**. No dice **cómo se configura la red** para cumplirlo: eso lo dice el **catálogo de servicios** (*service catalog*) del OSS, el recetario técnico que estudia el curso [OSS: los sistemas que operan la red](https://aaramirez.github.io/oss/temario.html).

La unión entre los dos es un apuntador. La especificación de producto «Internet residencial por fibra» no guarda comandos de la **OLT** (*Optical Line Terminal*, el equipo de la central de donde salen las fibras) ni perfiles del **BNG** (*Broadband Network Gateway*, el equipo que abre las sesiones de Internet): guarda una referencia al servicio técnico que la realiza (en la TMF620, el campo `serviceSpecification`), y le pasa las características que el cliente eligió, como la velocidad. Cuando Carmen compra «Hogar 500 + Voz», el pedido lleva dos cosas al OSS: el servicio de Internet con bajada de 500 y subida de 250, y el servicio de telefonía con su línea. Cómo el OSS lo descompone en puertos, **VLAN** (*Virtual LAN*, red local virtual: una etiqueta que separa el tráfico de cada servicio), perfiles y números es tema de ese curso.

Esa separación tiene una consecuencia muy práctica para mercadeo. **Mientras la oferta nueva use características que el catálogo de servicios ya conoce, no hay que pedirle nada a la red**: una promoción, un paquete o un precio nuevo con las velocidades de siempre se configura en el catálogo de productos y listo. Pero si la oferta inventa una característica técnica nueva, por ejemplo un plan de 800 megas que la red nunca configuró, alguien tiene que crear antes la receta en el catálogo de servicios, probarla en la red y recién entonces vender. El laboratorio «Diseña un plan» te avisa cuando eso pasa.

## Tiempo de lanzamiento: lo que cuesta un plan nuevo con un buen catálogo y con uno malo

El **tiempo de lanzamiento** (*time to market*) es lo que tarda una idea comercial en estar a la venta. En un operador con un buen catálogo, la promoción de diciembre de Fibra Ejemplo recorre este camino:

1. Mercadeo arma la oferta en el catálogo, reutilizando las especificaciones y los precios que ya existen: un día.
2. Se configuran las reglas (canal web, fechas, permanencia) y las alteraciones de precio: un día.
3. Se simulan ventas y se emiten facturas de muestra para revisar que la cuarta factura suba a US$52 y que la salida anticipada se calcule bien: dos días.
4. Se publica y los canales la leen del catálogo: un día.

Cinco días hábiles. Ahora el mismo pedido en un operador donde los precios están **escritos dentro de los programas**: el precio en el código de la facturación, las reglas en el de la web, la permanencia en una planilla de atención. Mercadeo pide un desarrollo; sistemas lo estima, lo pone en la fila de proyectos, lo programa en tres sistemas, lo prueba junto y lo instala en una ventana de cambios. Seis a diez semanas, si nada se cruza. Para cuando sale, diciembre ya pasó.

*Diagrama: **Lanzar la promoción de diciembre con dos catálogos (tiempos de ejemplo).** Dos líneas de tiempo horizontales en semanas. Arriba, con un buen catálogo: cuatro tramos cortos (armar la oferta, reglas y precios, factura de muestra, publicar) que suman una semana, y la venta empieza el 1 de diciembre. Abajo, con los precios en el código: pedido de desarrollo, espera en la fila de proyectos, programación en facturación, web y CRM, pruebas integradas y ventana de cambios, que suman unas ocho semanas; la venta empieza en enero, con la promoción de diciembre vencida. Una línea vertical marca el 1 de diciembre.* ([ver el diagrama](https://aaramirez.github.io/bss/04-catalogo-de-productos.html#04-diagrama-6))

El tiempo no es el único costo. Un catálogo malo empuja a **copiar en vez de reutilizar**: como crear una oferta es caro, se clona una parecida y se la cambia un poco. Así nacen los catálogos con cientos de planes casi iguales que nadie se anima a borrar, cada uno con sus reglas, sus clientes y su manera de facturarse.

En el mercado hay catálogos que vienen dentro de las suites de BSS de la industria y otros que se venden como un componente aparte; las plataformas de gestión para proveedores de Internet pequeños suelen traer uno sencillo, a veces solo una lista de planes con su precio. Ninguno es mejor en abstracto: lo que importa es si separa especificación, oferta y precio, si guarda versiones y fechas, y si los demás sistemas lo leen en vez de copiarlo.

> **Un caso real.** Un operador FTTH de la región revisó su catálogo después de varios años de crecer rápido y encontró más de cuatrocientas ofertas activas para menos de una docena de velocidades reales. La mayoría eran copias de una campaña con un detalle cambiado: otro nombre, otra fecha, otro canal. Muchas no tenían fecha de fin, y algunas seguían vendiéndose por un canal que nadie recordaba haber habilitado. Cada cambio de precio exigía tocar decenas de ofertas, y siempre se escapaba alguna. El proyecto de limpieza tardó un año: definir pocas especificaciones, rearmar las ofertas como combinación de piezas reutilizables, retirar de la venta las copias, migrar a sus clientes por grupos con aviso y prohibir que se guarde una promoción sin las dos fechas. La lección: el catálogo se ensucia de a una oferta por vez, y se limpia mucho más caro de lo que costó ensuciarlo.

La idea con la que cierra este capítulo es la que ordena todo el catálogo: **un catálogo bien hecho convierte un plan nuevo en configuración, no en un proyecto.**

### Pruébate

- **¿Qué diferencia hay entre una especificación de producto y una oferta?**
  Respuesta: La especificación es qué se vende y qué características tiene (Internet por fibra, con velocidad 200, 500 o 1.000); la oferta es cómo se vende: nombre comercial, precio, canales, fechas y condiciones. Una especificación puede estar en muchas ofertas.
- **Clasifica estos cargos de la oferta de Carmen: la mensualidad, la instalación, los minutos a celulares y la ONT no devuelta.**
  Respuesta: La mensualidad es un cargo recurrente; la instalación, un cargo único (con una alteración de −100 % en la web); los minutos a celulares, un cargo por uso (US$0,05 el minuto); la ONT no devuelta, un cargo único condicional de US$60.
- **¿Cuáles son las dos fechas de una promoción y qué pasa si falta cada una?**
  Respuesta: La fecha de venta (hasta cuándo se puede contratar) y la duración del beneficio para cada cliente (cuántos meses dura el descuento). Sin la primera, la promoción se vende para siempre; sin la segunda, el cliente tiene un descuento eterno.
- **Carmen se va de Fibra Ejemplo después de ocho meses. ¿Cuánto paga por la instalación que le regalaron?**
  Respuesta: US$40 × 4 ÷ 12 = US$13,33, porque le faltan cuatro meses para cumplir la permanencia de doce.
- **El precio de «Hogar 200» sube de US$27 a US$30. ¿Por qué el catálogo crea una versión nueva en lugar de cambiar el precio?**
  Respuesta: Para que las ventas nuevas usen el precio nuevo sin cambiarles el precio sin aviso a los clientes que ya estaban, y para que cualquier factura vieja se pueda reconstruir con la versión y el precio que tenía.
- **Mercadeo quiere lanzar un plan de 800 megas. ¿Alcanza con configurarlo en el catálogo de productos?**
  Respuesta: No: 800 megas es una característica técnica que la red nunca configuró. Primero el OSS tiene que crear la receta en su catálogo de servicios y probarla en la red; después se arma la oferta comercial.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la canibalización de productos y cómo se mide cuando un plan nuevo le quita clientes a otro del mismo operador?
   Pista: busca «canibalización de productos telecomunicaciones».
2. ¿Qué dice la ley de tu país sobre la permanencia mínima en los contratos de telecomunicaciones y sobre cómo se calcula la salida anticipada?
   Pista: busca en el sitio de tu regulador de telecomunicaciones o de protección al consumidor.
3. ¿Qué es un motor de reglas de negocio (*business rules engine*) y por qué algunos catálogos lo usan para las reglas de elegibilidad?
   Pista: busca «business rules engine Drools».
4. ¿Qué es el ARPU y cómo cambia cuando un operador vende más paquetes con descuento?
   Pista: búscalo en el informe trimestral de un operador que cotice en bolsa.
5. ¿Qué son los precios psicológicos (US$44,99 en lugar de US$45) y por qué casi todos los operadores los usan?
   Pista: busca «precios psicológicos» o «charm pricing».

### Para saber más

- [BSS: del producto a la factura, capítulo 34 de Cómo funciona un telco](https://aaramirez.github.io/telco/34-bss.html) · lectura
- [TMF620 Product Catalog Management API, especificación pública de TM Forum (inglés)](https://github.com/tmforum-apis/TMF620_ProductCatalog) · norma
- [TMF679 Product Offering Qualification API, especificación pública de TM Forum (inglés)](https://github.com/tmforum-apis/TMF679_ProductOfferingQualification) · norma
- [TMF671 Promotion API, especificación pública de TM Forum (inglés)](https://github.com/tmforum-apis/TMF671_Promotion) · norma
- [Product bundling (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Product_bundling) · lectura
