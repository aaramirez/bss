---
titulo: "La arquitectura del BSS: comprar, construir e integrar"
curso: "BSS: los sistemas del negocio del operador"
posicion: "Capítulo 12 de 13"
url: https://aaramirez.github.io/bss/12-arquitectura-del-bss.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La arquitectura del BSS: comprar, construir e integrar

*El pedido de Carmen toca nueve sistemas antes de su primera factura. Este capítulo muestra cómo se arman esos sistemas, cómo se hablan entre sí, quién es el dueño de cada dato, dónde conviene que corran y cómo se cuidan los datos del cliente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/12-arquitectura-del-bss.html.

El miércoles 3 de diciembre a las 20:04, Carmen Díaz aprieta «Contratar» en la web de Fibra Ejemplo. Elige «Hogar 500 + Voz», acepta la promoción web y deja registrada su tarjeta para el débito automático. En la pantalla aparece el pedido `PC-48213`. El viernes a las 11:05 tiene Internet, y el lunes 8 sale su primera factura.

En esos cinco días, el pedido pasó por la web, el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), el catálogo, la gestión de pedidos, el **OSS** (*Operations Support Systems*, los sistemas que operan la red), la facturación, la pasarela de pagos, las notificaciones y el almacén de datos: nueve sistemas que tuvieron que enterarse de lo mismo, en orden y sin que nadie copiara un dato a mano. Los capítulos anteriores abrieron cada pieza del **BSS** (*Business Support Systems*, sistemas de soporte al negocio); este las mira juntas: si conviene comprar todo junto o por partes, cómo se hablan, quién es dueño de cada dato, dónde corren y cómo se protegen los datos de Carmen.

*Diagrama: **Dónde estamos.** Cinco franjas, de arriba abajo. Arriba, los canales: la web, la app, la tienda y el centro de llamadas. Debajo, en color tierra, las piezas del BSS que recorrió el curso, del CRM al aseguramiento de ingresos. En el medio, resaltada, la franja de este capítulo: la capa de integración, con las APIs que contestan preguntas y el bus de eventos que reparte avisos. Más abajo, en azul, el OSS y el **NMS** (*Network Management System*, el sistema que vigila los equipos de la red), y la red: la **OLT** (*Optical Line Terminal*, el equipo de fibra de la central), el **BNG** (*Broadband Network Gateway*, el equipo que autoriza y limita la conexión de cada cliente) y la **ONT** (*Optical Network Terminal*, el equipo de fibra de la casa). A la derecha, de arriba abajo, la columna de los datos maestros y el almacén de datos, que atraviesa todas las franjas, y un candado que recuerda que la seguridad también es de todas. Atenuado, lo que es de otros cursos.* ([ver el diagrama](https://aaramirez.github.io/bss/12-arquitectura-del-bss.html#12-diagrama-1))

## Suite convergente o componentes: comprar la cocina entera o armarla por partes

> **Imagínalo así.** Piensa en equipar una cocina. Puedes comprar una **cocina integral** a un solo fabricante: los muebles, el horno, la campana y el fregadero llegan medidos para encajar, los instala el mismo equipo y, si algo falla, llamas a un solo número. O puedes **armarla por partes**: el mejor horno de una marca, la mejor heladera de otra y los muebles de un carpintero. Te queda justo lo que querías, pero alguien tiene que medir, unir y responder cuando el horno no entra en el hueco.

En un operador pasa lo mismo. La primera opción es una **suite convergente** (*convergent BSS suite*): un solo producto, de un solo proveedor, que trae el CRM, el catálogo, la gestión de pedidos, el cobro, la facturación y la cobranza, con un único **modelo de datos** (*data model*), la forma común en que todas las piezas guardan clientes, productos y cuentas. «Convergente» quiere decir que cobra en el mismo sistema el prepago y el postpago, el fijo y el móvil, Internet y la televisión, en vez de tener una plataforma de cobro para cada cosa.

La segunda opción es armar el BSS con **componentes** elegidos uno por uno, lo que en inglés se llama *best of breed* (lo mejor de cada clase): un CRM de un proveedor, un catálogo de otro, una facturación de un tercero y quizás la gestión de pedidos desarrollada en casa. Cada pieza puede ser la mejor en lo suyo; a cambio, alguien tiene que integrarlas.

*Diagrama: **Una suite o varios componentes.** A la izquierda, la suite convergente: un solo bloque de color tierra con las seis piezas adentro, sobre una única base de datos, y una sola línea hacia el OSS. A la derecha, los componentes: seis bloques separados, de tres proveedores distintos y uno propio, cada uno con su base de datos y unidos por la capa de integración. Debajo, la tabla compara cinco criterios: tiempo para arrancar, costo de integración, flexibilidad para elegir cada pieza, independencia del proveedor y cambiar una pieza sin tocar las demás. Los puntos llenos marcan qué opción gana en cada fila.* ([ver el diagrama](https://aaramirez.github.io/bss/12-arquitectura-del-bss.html#12-diagrama-2))

Ninguna gana siempre. Las ventajas de la suite son la rapidez para arrancar, un modelo de datos coherente (el cliente del CRM y el de la factura son el mismo registro) y un solo responsable cuando algo falla. Su riesgo es la **dependencia del proveedor** (*vendor lock-in*): cambiar una pieza suele ser imposible sin cambiar todo, y el proveedor decide el ritmo de las mejoras y el precio de las licencias.

Los componentes dan **flexibilidad**: se cambia el CRM sin tocar la facturación, se elige lo mejor del mercado en cada pieza y se negocia con varios proveedores. El precio es la **integración** (*integration*): cada pieza trae su propio modelo de datos, y alguien tiene que traducir el cliente de un sistema al cliente del otro, mantener esas traducciones vivas cuando un proveedor saca una versión nueva y responder cuando el dato no coincide.

En la práctica casi todos mezclan: una suite para el núcleo del cobro y componentes alrededor para lo que los diferencia, como la app. Para que esa mezcla no se vuelva una maraña, la industria propone el marco **ODA** (*Open Digital Architecture*, arquitectura digital abierta) del TM Forum, que el capítulo 2 presenta: el BSS armado con componentes de funciones bien delimitadas que se hablan con las **Open APIs** (las interfaces abiertas del TM Forum, con nombre y número). Un componente que cumple las APIs del catálogo o del pedido se puede reemplazar por otro que cumpla las mismas, como una pieza de un juego de construcción.

El mapa de todos los sistemas del operador, no solo los del negocio, y los marcos para dibujarlo están en el curso [Arquitectura de sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/temario.html). Aquí nos quedamos dentro del BSS.

## Cómo se hablan los sistemas: punto a punto, bus de integración y eventos

Vuelve al viernes a las 11:05. El OSS termina el alta de Carmen y le avisa al BSS que la orden de servicio `OS-77120` quedó completa. Varios sistemas tienen que hacer algo: la gestión de pedidos cierra el pedido `PC-48213`; la facturación abre la cuenta `CF-48214` y empieza a contar los días de servicio desde el 5 de diciembre; el CRM marca a Carmen como «activa»; las notificaciones le mandan «¡Ya tienes Internet!». ¿Cómo se entera cada uno?

Las formas de cablear esa conversación, con sus ventajas y sus costos en todo el mapa del operador, están a fondo en el capítulo [«Cómo se hablan los sistemas: APIs, eventos y buses»](https://aaramirez.github.io/arquitectura-de-sistemas-telco/09-apis-eventos-y-buses.html) del curso Arquitectura de sistemas de un telco, y cómo se construyen, en el curso [Backend y APIs](https://aaramirez.github.io/backend/temario.html). Aquí va el resumen y lo que cada forma significa para la factura de Carmen.

**Punto a punto** (*point-to-point integration*). La gestión de pedidos llama, una por una, a la **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) de la facturación, a la del CRM y a la de las notificaciones. Es lo más directo, pero si cada uno de *n* sistemas habla con todos los demás, hacen falta *n* × (*n* − 1) ÷ 2 conexiones: con los 9 del pedido de Carmen, 36. Y cada llamada tiene que saber qué hacer si el otro lado no contesta: si la facturación estaba caída y nadie repitió la llamada, Carmen queda activa en el CRM y sin cuenta, navegando sin factura.

**Bus de integración** (*Enterprise Service Bus*, ESB, bus de servicios empresarial). Un programa en el medio al que cada sistema se conecta una sola vez y que recibe, traduce y entrega los mensajes. Con *n* sistemas hacen falta *n* conexiones, no *n* × (*n* − 1) ÷ 2. Su riesgo es que, como traduce, con los años se llena de reglas de negocio que nadie documenta. MuleSoft y WSO2 son ejemplos públicos del mercado.

**Eventos.** La gestión de pedidos **publica un evento** (*event*), un mensaje corto que dice «el pedido `PC-48213` pasó a `completed` el 5 de diciembre a las 11:05», en un **intermediario de mensajes** (*message broker*), que se lo entrega a todos los que se **suscribieron** (*subscribed*). Es el patrón de **publicar y suscribir** (*publish/subscribe*); Apache Kafka y RabbitMQ son ejemplos públicos del mercado. Quien publica no sabe quién escucha, y si la facturación está en mantenimiento, el intermediario le guarda el evento: el pedido de Carmen se demora, no se pierde.

*Diagrama: **El cierre del pedido de Carmen, contado con eventos.** Seis participantes arriba: el OSS, la gestión de pedidos, el intermediario de mensajes, la facturación, el CRM y las notificaciones; el tiempo corre hacia abajo. ① El OSS avisa que la orden `OS-77120` está `completed`. ② La gestión de pedidos cierra el pedido `PC-48213` y ③ publica un solo evento de cambio de estado. ④ El intermediario intenta entregárselo a la facturación, que está en mantenimiento: la copia queda guardada. ⑤ Se lo entrega al CRM, que marca a Carmen como activa, y ⑥ a las notificaciones, que le mandan el mensaje; cada uno confirma con un «recibido». ⑦ Cuando la facturación vuelve, el intermediario reintenta y la facturación abre la cuenta `CF-48214` con fecha de inicio el 5 de diciembre. A la derecha, las fases: el aviso de la red, la publicación y el reparto.* ([ver el diagrama](https://aaramirez.github.io/bss/12-arquitectura-del-bss.html#12-diagrama-3))

Para el BSS, los eventos traen tres obligaciones que se notan en la factura:

- **Ser idempotente** (*idempotent*): un evento puede llegar dos veces, y procesarlo dos veces tiene que dar lo mismo que procesarlo una. Si la facturación abre dos cuentas para Carmen, le llegan dos facturas y dos débitos.
- **Cobrar desde la hora del hecho, no desde la del aviso**: si la facturación se entera el sábado, igual cobra desde el viernes 5, la fecha que trae el evento.
- **Convivir con la consistencia eventual** (*eventual consistency*): durante unos minutos, o unas horas si alguien estaba caído, el CRM dice «activa» y la facturación todavía no tiene la cuenta. El área de atención tiene que saber que eso pasa, para no crear la cuenta a mano y duplicarla.

Los eventos no reemplazan a las APIs. La **API síncrona** (*synchronous*) se usa cuando quien pregunta necesita la respuesta para seguir: ¿la tarjeta fue aprobada?, ¿cuánto saldo tiene este cliente prepago? El **evento asíncrono** (*asynchronous*), cuando algo ya pasó y otros reaccionan a su ritmo: el pedido se completó, el pago entró, la factura se emitió.

Las Open APIs del TM Forum traen el mecanismo de los eventos incorporado. Cada API, como la de pedidos de producto (**TMF622**, *Product Ordering*), define un recurso `/hub` donde otro sistema registra la dirección en la que quiere recibir avisos, y una lista de eventos con nombre: que se creó un pedido, que cambió su estado, que le falta información. Lo verás en la práctica de esta sección.

> **Laboratorio interactivo: Mapa de integraciones: el aviso del pedido de Carmen**
>
> Elige cómo se entera la facturación de que el pedido de Carmen se completó: con una llamada directa o con un evento. Después pon la facturación en mantenimiento, haz que el aviso llegue dos veces y cambia la fecha que toma como inicio del cobro. Mira qué sistemas se enteran y qué dice la primera factura de Carmen. Cómo crecen las conexiones al sumar sistemas se prueba en el laboratorio «Crece el mapa» del capítulo 9 de Arquitectura de sistemas de un telco.
>
> La llamada directa no reintenta, como muchas integraciones hechas a mano. Montos en dólares, con el impuesto de ejemplo del 15 % incluido: Hogar 500 + Voz a US$52, prorrateo por días sobre un mes de 30, promoción web del 25 % e instalación bonificada.
>
> Se usa en la página: https://aaramirez.github.io/bss/12-arquitectura-del-bss.html#12-lab-1

### Práctica (en la terminal): Lee los eventos de una Open API del TM Forum

Vas a descargar la especificación pública de la API de pedidos de producto (TMF622) desde el repositorio del TM Forum en GitHub y buscar en ella el recurso `/hub` y los eventos que publica. Solo descargas un archivo de texto a tu carpeta actual; no te conectas a ningún sistema de un operador.

```
# Windows (PowerShell)
curl.exe -sL -o tmf622.json https://raw.githubusercontent.com/tmforum-apis/TMF622_ProductOrder/main/TMF622-ProductOrder-v4.0.0.swagger.json
Select-String -Path tmf622.json -Pattern '"/hub[^"]*"|"/listener/[A-Za-z]*"' -AllMatches | ForEach-Object { $_.Matches.Value } | Sort-Object -Unique
Select-String -Path tmf622.json -Pattern '"registerListener"' -Context 0,3

# macOS y Linux
curl -sL -o tmf622.json https://raw.githubusercontent.com/tmforum-apis/TMF622_ProductOrder/main/TMF622-ProductOrder-v4.0.0.swagger.json
grep -o '"/hub[^"]*"\|"/listener/[A-Za-z]*"' tmf622.json | sort -u
grep -A 3 '"registerListener"' tmf622.json
```

1. Mira la lista que devuelve el segundo comando: arriba, `/hub` y `/hub/{id}`; debajo, una ruta `/listener/…` por cada evento.
2. Busca el evento que usaría la facturación para enterarse de que el pedido de Carmen se completó.
3. Lee el resultado del tercer comando: la operación que da de alta a un suscriptor.

**Qué observar:** el `/hub` es la puerta para suscribirse: otro sistema hace un `POST` con la dirección donde quiere recibir los avisos (`registerListener`, «registrar un oyente») y queda anotado. Las rutas `/listener/…` describen la forma de cada aviso, del lado de quien lo recibe: `productOrderCreateEvent` (se creó un pedido), `productOrderStateChangeEvent` (cambió su estado; la que usaría la facturación), `productOrderInformationRequiredEvent` (al pedido le falta un dato) y otros. Es el patrón de publicar y suscribir de esta sección, escrito en una norma: quien publica no necesita saber quién escucha.

## Datos maestros: un dueño para el cliente, el producto y el precio

El capítulo 1 dejó una regla: cada dato tiene un solo sistema dueño. El curso Arquitectura de sistemas de un telco le dedica su capítulo [«La fuente de verdad»](https://aaramirez.github.io/arquitectura-de-sistemas-telco/02-fuente-de-verdad.html), con los diez datos del operador y su dueño; aquí van los del BSS. Los **datos maestros** (*master data*) son los datos que casi todos los sistemas usan y que cambian poco: quién es el cliente, qué productos existen, cuánto valen, qué cuenta paga. Frente a ellos están los **datos transaccionales** (*transactional data*), los que nacen todos los días: un pedido, una llamada, una factura, un pago.

Para cada dato maestro hay que decidir, por escrito, cuál es la **fuente de verdad** (*single source of truth*): el único sistema donde ese dato se crea y se cambia. Los demás guardan copias, pero las copias se actualizan **desde** la fuente, nunca al revés. En el BSS de Fibra Ejemplo, el reparto es este:

| Dato maestro | Fuente de verdad | Open API que lo publica | Quién guarda copia |
|---|---|---|---|
| La persona y sus contactos (Carmen, su documento, su teléfono) | CRM | TMF632 (*Party*), TMF629 (*Customer*) | facturación, cobranza, notificaciones |
| La cuenta que paga (`CF-48214`, su ciclo del 8, su medio de pago) | facturación | TMF666 (*Account*) | CRM, cobranza |
| Los productos, sus precios y sus promociones («Hogar 500», US$45; 25 % por 3 meses) | catálogo | TMF620 (*Product Catalog*) | web, pedidos, facturación |
| Lo que cada cliente tiene contratado («Hogar 500 + Voz» desde el 5 de diciembre) | inventario de producto | TMF637 (*Product Inventory*) | facturación, aseguramiento de ingresos |
| El servicio (`SRV-48214-01`), el puerto, la ONT y el perfil de la red | inventario del OSS | (curso OSS) | atención, aseguramiento de ingresos |

*Diagrama: **Cada dato maestro con su dueño.** Cuatro columnas, una por fuente de verdad: el CRM (la persona), el catálogo (el producto y el precio), el inventario de producto (lo contratado) y la facturación (la cuenta). En cada columna, arriba, el dueño en color tierra con el dato que crea; debajo, las copias que otros sistemas guardan, unidas por flechas que bajan siempre desde el dueño. Abajo, en naranja, el camino prohibido: una flecha que intenta subir de una copia al dueño, tachada.* ([ver el diagrama](https://aaramirez.github.io/bss/12-arquitectura-del-bss.html#12-diagrama-4))

Cuando la regla no se cumple, los síntomas son conocidos. La dirección de Carmen se corrige en el CRM pero no en la facturación, y la factura llega a la casa vieja. Mercadeo baja un precio en el catálogo, pero la facturación tiene su propia tabla y sigue cobrando el viejo: cobro de más y reclamos. O al revés: el precio sube, la web lo anuncia y la facturación cobra el anterior durante meses, una fuga como las del capítulo 11.

Para evitarlo hay tres herramientas: **la decisión escrita**, una tabla como la de arriba aprobada por las áreas; **el mecanismo de copia**, en el que el dueño publica un evento y las copias se actualizan solas, en vez de esperar a alguien que lo cargue a mano o a un archivo nocturno; y, en los operadores grandes, la **gestión de datos maestros** (*Master Data Management*, MDM), un sistema que junta las versiones de un mismo cliente y arma el **registro maestro** (*golden record*), la versión única que todos consultan.

El precio merece un cuidado especial, porque se mueve en el tiempo. El catálogo no debe guardar «Hogar 500 vale US$45», sino «Hogar 500 vale US$45 **desde** tal fecha», y cada factura debe usar el precio vigente en el período que cobra. Así, un cambio de precio anunciado para el próximo ciclo se carga hoy, con su fecha de inicio, y no a medianoche por alguien de guardia.

> **Laboratorio interactivo: La fuente de verdad**
>
> Mercadeo sube « + Voz» de US$7 a US$8 desde el ciclo del 8, el de Carmen (los precios incluyen el impuesto). Elige en qué sistema se hace el cambio, cómo llega la copia a la facturación y a qué hora se carga. Mira qué precio anuncia la web, qué dice la factura de Carmen y cuánto se cobra de más o de menos en todo el ciclo.
>
> El ciclo del 8 corre a la 01:00 del día 8. Los clientes recibieron el aviso del precio nuevo con un mes de anticipación. Los 10.000 clientes del ciclo con « + Voz» son un número de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/bss/12-arquitectura-del-bss.html#12-lab-2

## Del operador pequeño al grande

La arquitectura que conviene depende del tamaño y de la etapa del operador. No es lo mismo cobrarle a dos mil clientes de un pueblo que a dos millones en tres países.

**El operador pequeño**, con unos pocos miles de clientes, suele arrancar con una **plataforma de gestión para ISP** (*ISP management platform*; ISP es *Internet Service Provider*, proveedor de servicios de Internet): un solo producto, casi siempre en la nube, que junta la ficha del cliente, los planes, la facturación, la cobranza, los tickets de soporte y, muchas veces, el corte y la reconexión automáticos conectándose directo al BNG o al router de borde. Splynx, Sonar o UISP son ejemplos públicos del mercado, y en América Latina hay varias plataformas regionales de este tipo. El capítulo 34 de [«Cómo funciona un telco»](https://aaramirez.github.io/telco/34-bss.html) las presenta. Su gran ventaja es la velocidad: se puede estar facturando en semanas.

**El operador mediano**, como Fibra Ejemplo con sus cien mil clientes, empieza a sentir los límites de esa plataforma: quiere promociones más finas, una app propia, ventas a empresas, un orquestador que hable con el OSS por API. Aparece la arquitectura mixta, y la integración pasa a ser un trabajo de tiempo completo.

**El operador grande**, con millones de clientes, fijo y móvil y varios países, suele usar una suite convergente de la industria (Amdocs, Ericsson, Netcracker u Oracle Communications son ejemplos públicos del mercado) o un BSS por componentes alineado con ODA.

|  | Pequeño (unos miles) | Mediano (decenas a cientos de miles) | Grande (millones) |
|---|---|---|---|
| Forma típica | Plataforma de gestión para ISP | Mixta: núcleo comprado y piezas alrededor | Suite convergente o componentes ODA |
| Integración | La trae la plataforma | Capa propia: APIs y eventos | Intermediario de eventos, MDM, gobierno de APIs |
| Quién la sostiene | El dueño y un técnico | Un pequeño equipo de sistemas | Arquitectura, integración y operación por separado |
| Su riesgo principal | Quedarse chico al crecer | La maraña de integraciones | La complejidad y el costo |

El paso de una fila a la siguiente casi nunca es suave: es una migración, y el capítulo 13 está dedicado a ella. Lo importante aquí es la señal para moverse: cuando el negocio pide algo cada mes y la respuesta es «la plataforma no lo permite», o cuando hay personas copiando datos de una pantalla a otra para cubrir lo que la plataforma no integra.

## En la nube o en casa

La otra decisión es dónde corren los sistemas. Hay tres respuestas, y casi todos los operadores mezclan las tres.

**En casa** (*on-premises*): los servidores son del operador y están en su propio centro de datos o en uno alquilado. El operador controla todo, de las versiones a quién entra a la sala, y los datos nunca salen. A cambio, compra el equipo por adelantado, lo que en finanzas se llama **CAPEX** (*capital expenditure*, gasto de capital), y necesita un equipo que lo opere, lo actualice y lo respalde.

**En la nube como infraestructura** (*IaaS*, *Infrastructure as a Service*, infraestructura como servicio): el operador instala su software en servidores alquilados a un proveedor de nube pública, como AWS, Microsoft Azure o Google Cloud (ejemplos públicos del mercado). Paga por uso, como **OPEX** (*operating expenditure*, gasto operativo), puede crecer en minutos para el día que corre un ciclo de facturación y achicarse después, pero sigue a cargo de su software.

**En la nube como servicio** (*SaaS*, *Software as a Service*, software como servicio): el operador no instala nada; usa el sistema del proveedor por Internet y paga una suscripción, normalmente por cliente o por usuario. El proveedor se ocupa de los servidores, las copias de respaldo y las versiones nuevas. Es lo más común hoy para el CRM y para las plataformas de gestión para ISP.

La decisión se toma mirando tres cosas:

- **Costos**: la nube convierte una compra grande en un pago mensual y evita pagar por capacidad ociosa, pero a largo plazo, con una carga estable y grande, puede salir más cara que los servidores propios. La cuenta hay que hacerla con cinco años de horizonte, sumando personas, energía y licencias.
- **Control**: en SaaS el proveedor decide cuándo cambia la versión. Para el núcleo del cobro, donde un cambio mal probado son cien mil facturas mal emitidas, muchos operadores prefieren controlar el calendario.
- **Cumplimiento** (*compliance*): las leyes de protección de datos personales y, en algunos países, el regulador de telecomunicaciones pueden exigir que ciertos datos se guarden en el país o que el operador pueda auditarlos. La **residencia de datos** (*data residency*), el país donde físicamente quedan guardados, se pacta en el contrato con el proveedor de nube y se elige al configurar la **región** (*region*), el grupo de centros de datos donde corre el servicio.

Hay un cuarto criterio, técnico: la **latencia** (*latency*), el tiempo que tarda una consulta en ir y volver. El cobro en línea del prepago (capítulo 8) pregunta el saldo en cada llamada, así que suele correr cerca de la red aunque el resto del BSS esté en la nube.

### Práctica (en la terminal): ¿Dónde te atiende un sistema en la nube?

Vas a mirar qué hay detrás de la dirección de dos proveedores de software en la nube con dos consultas de solo lectura: una al **DNS** (*Domain Name System*, sistema de nombres de dominio), que traduce el nombre a una dirección, y otra que pide solo las cabeceras de la página principal.

```
# Windows (PowerShell)
nslookup www.salesforce.com
curl.exe -sI https://www.hubspot.com

# macOS y Linux
nslookup www.salesforce.com
curl -sI https://www.hubspot.com
```

1. En la respuesta de `nslookup`, mira el nombre canónico y los alias: ¿terminan en `akamaiedge.net`, `edgekey.net` o algo parecido?
2. En las cabeceras de `curl`, busca las líneas `server:` y `cf-ray:`.
3. Copia una de las direcciones IP que devolvió `nslookup` y búscala en [bgp.he.net](https://bgp.he.net/) para ver a qué red pertenece.

**Qué observar:** la puerta de entrada no es el centro de datos del proveedor, sino una **red de distribución de contenidos** (*CDN*, *Content Delivery Network*) como Akamai o Cloudflare, con servidores cerca de ti. El final de la cabecera `cf-ray` es el código de aeropuerto de la ciudad del servidor de Cloudflare que te atendió, por ejemplo `-MIA` o `-GRU`. Los datos de los clientes, en cambio, viven en la región que se pactó en el contrato. Desde afuera no se puede saber cuál es: por eso la residencia de datos se pregunta y se firma, no se adivina. El resultado varía según tu país y tu operador.

## Seguridad de los datos del cliente

El BSS es probablemente el lugar con más datos personales del operador: la ficha de Carmen, a quién llamó y cuándo, cómo paga, si alguna vez se atrasó. Mucho de eso está protegido por las leyes de **datos personales** (*personal data*) del país, y el registro de las llamadas, además, por el secreto de las comunicaciones. Una filtración de datos del BSS no es un problema de sistemas: es un problema legal, de reputación y de confianza.

La seguridad del BSS se apoya en unas pocas prácticas que vale la pena reconocer:

- **Mínimo privilegio** (*least privilege*): cada persona ve solo lo que necesita para su trabajo. Lucía, la agente de atención, ve la vista 360 de Carmen, pero no exporta la base completa. Se implementa con **control de acceso basado en roles** (*Role-Based Access Control*, RBAC): los permisos se dan al rol («agente de atención», «analista de cobranza»), no a cada persona.
- **Cifrado** (*encryption*): los datos viajan cifrados entre sistemas, con **TLS** (*Transport Layer Security*, seguridad de la capa de transporte), y se guardan cifrados en las bases de datos y en las copias de respaldo.
- **Registro de auditoría** (*audit log*): cada vez que alguien abre la ficha de Carmen, queda anotado quién, cuándo y qué miró. Así se puede responder «¿quién vio mis datos?» y detectar a un empleado que consulta fichas sin motivo, uno de los fraudes internos del capítulo 11.
- **Enmascaramiento** (*data masking*): en los ambientes de prueba y de desarrollo no se usan datos reales, o se usan con los nombres, documentos y teléfonos reemplazados por valores ficticios. Es una regla que se pone a prueba en cada migración (capítulo 13).
- **Consentimiento y retención**: el BSS guarda para qué autorizó Carmen el uso de sus datos (el capítulo 3 lo trata) y borra o anonimiza lo que ya no hace falta guardar. El TM Forum tiene una Open API para la privacidad, la **TMF644** (*Privacy Management*).

### Los datos de la tarjeta: el BSS no los guarda

Carmen dejó registrada su tarjeta para el débito automático. ¿Dónde queda el número? La respuesta correcta es: **en ningún sistema del operador**. Las marcas de tarjetas exigen a quien guarda, procesa o transmite datos de tarjeta que cumpla la norma **PCI DSS** (*Payment Card Industry Data Security Standard*, norma de seguridad de datos de la industria de tarjetas de pago), con controles estrictos y auditorías anuales. Cuantos más sistemas tocan el número, más sistemas entran en el alcance de esas auditorías.

Por eso el BSS se diseña para no tocarlo. El formulario donde Carmen escribe el número es de la **pasarela de pago** (*payment gateway*), incrustado en la web de Fibra Ejemplo; la pasarela guarda la tarjeta y le devuelve al BSS un **token** (*token*), un código que representa esa tarjeta y que solo sirve para cobrarle a través de esa pasarela. El BSS guarda el token, la marca, los últimos cuatro dígitos (terminada en 7302) y la fecha de vencimiento (junio), que es todo lo que necesita para cobrar, para mostrarle a Lucía «tarjeta terminada en 7302» y para saber que después de junio esa tarjeta deja de servir. El capítulo 9 cuenta qué pasa el 23 de julio, cuando nadie la había cambiado. Si alguien robara la base del BSS, se llevaría tokens que no sirven fuera de esa pasarela. La Open API de medios de pago, la **TMF670** (*Payment Methods*), guarda justamente esa referencia, no el número.

*Diagrama: **El débito automático de Carmen sin el número de tarjeta en el BSS.** Cuatro participantes: Carmen en la web, la pasarela de pago, el BSS y el banco emisor de la tarjeta. ① Carmen escribe el número en el formulario de la pasarela, incrustado en la web. ② La pasarela lo valida con el banco y ③ guarda la tarjeta en su bóveda. ④ Le devuelve al BSS solo un token, la marca, los últimos cuatro dígitos y el vencimiento. Cada mes, ⑤ el BSS pide el cobro de la factura con el token y ⑥ la pasarela cobra con el banco y ⑦ devuelve «aprobado» o «rechazado». La franja de la pasarela y del banco está marcada como zona PCI DSS; el BSS queda afuera.* ([ver el diagrama](https://aaramirez.github.io/bss/12-arquitectura-del-bss.html#12-diagrama-5))

Cómo funcionan las pasarelas por dentro, la tokenización y la autenticación del tarjetahabiente está en el curso [Pasarelas de pago](https://aaramirez.github.io/pasarelas-de-pago/). Lo que el BSS hace con el pago una vez aprobado, de la aplicación a la factura a la reconexión, es el capítulo 9 de este curso.

> **Un caso real.** Un operador FTTH de la región creció integrando cada sistema nuevo con llamadas directas a los que ya tenía. Funcionó hasta que reemplazó su sistema de pagos: el nuevo usaba otra API, y una de las integraciones olvidadas era la que avisaba a la red que un cliente había pagado. Durante un fin de semana, los clientes suspendidos que pagaban en agentes quedaban cortados hasta que alguien de guardia los reconectaba a mano, uno por uno, a medida que llamaban. La corrección inmediata fue un listado diario de «pagados y todavía suspendidos». La de fondo fue un inventario de integraciones, con dueño y documentación para cada una, y un evento único de «pago aplicado» al que se suscriben la cobranza, la red y las notificaciones, en vez de que el sistema de pagos llame a cada uno.

> **En la práctica.** Cuando un proyecto propone un sistema nuevo, conviene hacer cuatro preguntas antes de hablar de pantallas: ¿de qué datos va a ser dueño y de cuáles va a guardar copia?, ¿cómo se va a enterar de los cambios: por API, por eventos o por un archivo nocturno?, ¿dónde va a correr y dónde quedan los datos?, ¿quién va a poder ver qué? Si alguna no tiene respuesta, la integración la va a inventar alguien más tarde, y casi siempre a mano.

El pedido de Carmen atravesó nueve sistemas sin que nadie copiara un dato porque cada uno sabía de qué era dueño y por dónde se enteraba de lo que pasaba en los demás. Lo que te llevas de este capítulo: **una arquitectura sana tiene un dueño por dato y contratos claros entre sistemas.**

### Pruébate

- **¿Qué significa que una suite de BSS sea «convergente»?**
  Respuesta: Que cobra en un mismo sistema el prepago y el postpago, el fijo y el móvil, Internet y la televisión, con un único modelo de datos, en vez de tener una plataforma de cobro para cada cosa.
- **Un operador tiene 10 sistemas que se hablan todos con todos, punto a punto. ¿Cuántas conexiones necesita, y cuántas con un bus de integración?**
  Respuesta: Punto a punto, 10 × 9 ÷ 2 = 45. Con un bus, 10: una por sistema.
- **¿Qué gana la gestión de pedidos al publicar un evento en vez de llamar a la facturación, al CRM y a las notificaciones?**
  Respuesta: No necesita saber quién escucha: se suscriben los interesados, se pueden agregar nuevos sin tocarla y, si uno está caído, el intermediario le guarda el evento hasta que vuelve.
- **¿Por qué un suscriptor de eventos debe ser idempotente?**
  Respuesta: Porque un evento puede llegar dos veces; si procesarlo dos veces no da el mismo resultado que una, se crean cuentas o cargos duplicados.
- **¿Cuándo conviene una API síncrona y cuándo un evento?**
  Respuesta: La API, cuando quien pregunta necesita la respuesta para seguir (factibilidad, saldo, aprobación de la tarjeta); el evento, cuando algo ya pasó y otros deben reaccionar a su ritmo (pedido completado, pago aplicado).
- **El precio de un plan está en el catálogo y en una tabla propia de la facturación. ¿Qué riesgo hay y cómo se evita?**
  Respuesta: Que se cambie en uno y no en el otro, y se cobre un precio distinto del anunciado. Se evita con el catálogo como única fuente de verdad, precios con fecha de vigencia y copias que se actualizan solas desde él, por ejemplo con eventos.
- **¿Qué guarda el BSS de la tarjeta de Carmen?**
  Respuesta: Un token de la pasarela, la marca, los últimos cuatro dígitos y el vencimiento. Nunca el número completo, para quedar fuera del alcance de PCI DSS.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el teorema CAP y qué dice sobre la consistencia de un sistema repartido en varios servidores?
   Pista: busca «teorema CAP consistencia disponibilidad particiones».
2. ¿Qué es una «cola de mensajes muertos» (*dead letter queue*) y qué hace un intermediario con un evento que nadie logra procesar?
   Pista: busca «dead letter queue Kafka RabbitMQ».
3. ¿Qué diferencia hay entre una API REST, una API GraphQL y una basada en gRPC?
   Pista: busca «REST vs GraphQL vs gRPC».
4. ¿Qué dice la ley de protección de datos personales de tu país sobre guardar datos de clientes en servidores fuera del país?
   Pista: busca «transferencia internacional de datos personales» y el nombre de tu país.
5. ¿Qué niveles de comercio define PCI DSS y por qué cambian las exigencias según el volumen de transacciones?
   Pista: busca «PCI DSS merchant levels».

### Para saber más

- [OSS y BSS: el mapa de los sistemas de un telco, capítulo 33 de Cómo funciona un telco](https://aaramirez.github.io/telco/33-oss-y-bss.html) · lectura
- [Arquitectura de sistemas de un telco (curso)](https://aaramirez.github.io/arquitectura-de-sistemas-telco/temario.html) · curso
- [Especificación de la API TMF622 de pedidos de producto (TM Forum en GitHub, inglés)](https://github.com/tmforum-apis/TMF622_ProductOrder) · referencia
- [What do you mean by «Event-Driven»?, de Martin Fowler (inglés)](https://martinfowler.com/articles/201701-event-driven.html) · lectura
- [Enterprise Integration Patterns: el catálogo de patrones de integración (inglés)](https://www.enterpriseintegrationpatterns.com/) · referencia
- [PCI Security Standards Council (inglés)](https://www.pcisecuritystandards.org/) · norma
