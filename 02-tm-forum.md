---
titulo: "El idioma común de la industria: TM Forum, eTOM, SID y Open APIs"
curso: "BSS: los sistemas del negocio del operador"
posicion: "Capítulo 02 de 13"
url: https://aaramirez.github.io/bss/02-tm-forum.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El idioma común de la industria: TM Forum, eTOM, SID y Open APIs

*Cuando la web de un proveedor le pasa el pedido de Carmen a los sistemas de otro, alguien tuvo que acordar antes qué es un «pedido», qué es un «cliente» y cómo se piden las cosas. Este capítulo presenta ese acuerdo: un mapa de procesos, un diccionario de datos, un catálogo de interfaces con número y una arquitectura por piezas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/02-tm-forum.html.

Cuando Carmen aprieta «Contratar», la web de Fibra Ejemplo no guarda el pedido: se lo manda a la gestión de pedidos, que es otro programa, de otro proveedor, instalado en otro lugar. La web dice «quiero crear un pedido para este cliente, con esta oferta, cobrado a esta cuenta», y la gestión de pedidos contesta «recibido, es el `PC-48213`». Esa conversación dura menos de un segundo y funciona porque los dos programas usan las mismas palabras, en el mismo orden y con el mismo significado.

No siempre fue así. Cada proveedor llamaba a las cosas a su manera («abonado», «suscriptor», «cuenta»), e integrar dos sistemas era escribir un traductor a mano. Este capítulo presenta el acuerdo con que la industria ordenó ese desorden: el **TM Forum** y sus marcos, que aparecen en cada licitación, cada integración y cada folleto de un proveedor de **BSS** (*Business Support Systems*, sistemas de soporte al negocio), los sistemas del cliente, el producto y el dinero.

*Diagrama: **Cuatro marcos, cuatro preguntas.** Cuatro bloques en fila, cada uno con la pregunta que responde y su pieza de la analogía de la obra. eTOM, el mapa de procesos: ¿qué hace un operador? SID, el diccionario de datos: ¿con qué datos lo hace? Las Open APIs, las interfaces con número: ¿cómo se piden las cosas los sistemas entre sí? ODA, la arquitectura por componentes: ¿cómo se arma el conjunto con piezas intercambiables? Debajo, el ejemplo de cada uno con el pedido de Carmen: el proceso de manejo de pedidos, la entidad «pedido de producto», la API TMF622 y el componente que la ofrece.* ([ver el diagrama](https://aaramirez.github.io/bss/02-tm-forum.html#02-diagrama-1))

## Qué es TM Forum y por qué un operador pequeño también lo usa

> **Imagínalo así.** Piensa en la construcción de una casa. Antes de empezar, el arquitecto usa una **lista de tareas de obra** que cualquier constructor reconoce: excavar, levantar muros, instalar la electricidad. Los materiales tienen **nombres y medidas normalizados**: todos saben qué es un ladrillo hueco de 12 o un caño de media pulgada. Los **enchufes y las cañerías** tienen formas estándar, así que el electricista y el plomero pueden trabajar sin conocerse. Y hoy existen **casas por módulos**: la cocina, el baño y los dormitorios llegan armados de fábricas distintas y encajan sobre una misma base, porque todos respetan las mismas conexiones.

El **TM Forum** (antes *TeleManagement Forum*) es una asociación internacional sin fines de lucro de operadores de telecomunicaciones, proveedores de sistemas y consultoras, con más de 800 empresas socias. Nació en 1988, con el nombre de *OSI/Network Management Forum*, para acordar cómo gestionar redes de distintos fabricantes, y con los años pasó a ordenar también los sistemas del negocio. Lo que publica se corresponde con las cuatro piezas de la obra:

- **eTOM** (*enhanced Telecom Operations Map*, mapa mejorado de operaciones de telecomunicaciones) es la lista de tareas: el mapa de todos los procesos de un operador.
- **SID** (*Shared Information/Data model*, modelo compartido de información y datos) es el catálogo de materiales: el diccionario de las cosas con que trabaja un operador y de cómo se relacionan.
- Las **Open APIs** (interfaces de programación abiertas) son los enchufes: contratos con número que dicen cómo un sistema le pide algo a otro.
- **ODA** (*Open Digital Architecture*, arquitectura digital abierta) es la casa por módulos: cómo se arma un BSS y un **OSS** (*Operations Support Systems*, sistemas de soporte a la operación, los que operan la red) con componentes intercambiables sobre una base común.

Hoy eTOM se publica como *Business Process Framework* y SID como *Information Framework*, pero en el día a día se siguen usando las siglas.

¿Por qué le importa esto a un operador como Fibra Ejemplo, que no diseña normas ni fabrica software? Porque **los proveedores lo hablan**: «cumple la TMF678» es una promesa concreta y comprobable. Porque **ahorra inventar**: qué es una cuenta de facturación o qué estados tiene un pedido ya tiene una respuesta aceptada por cientos de empresas. Y porque **le da un idioma para contratar**: puede pedir y comparar lo mismo a cinco proveedores, y cambiar uno sin rehacer todo lo demás.

## eTOM: el mapa de procesos, en niveles

eTOM responde a la pregunta «¿qué hace un operador?». No dice cómo se hace ni con qué sistema: lista y ordena **procesos** (*processes*), las tareas que un operador tiene que cumplir para funcionar, de modo que dos operadores puedan compararse y un proveedor sepa qué parte de la operación cubre su producto. La **UIT-T** (Sector de Normalización de las Telecomunicaciones de la Unión Internacional de Telecomunicaciones) lo adoptó como su recomendación de la serie **M.3050**.

El mapa se lee **por niveles**, como un índice que se abre:

- **Nivel 0**: tres grandes áreas. **Estrategia, infraestructura y producto** (*Strategy, Infrastructure & Product*): planificar, construir la red y crear productos. **Operaciones** (*Operations*): el trabajo de todos los días con los clientes que ya existen. Y **gestión de la empresa** (*Enterprise Management*): finanzas, personas, riesgos y todo lo que tiene cualquier empresa, sea o no de telecomunicaciones.
- **Nivel 1**: cada área se parte en una grilla de columnas y filas. Es el nivel que aparece en las presentaciones.
- **Nivel 2**: los procesos de cada casilla de la grilla, con nombre propio, como el manejo de pedidos del cliente.
- **Nivel 3 y siguientes**: los pasos de cada proceso, cada vez más finos, hasta llegar a algo que una persona o un sistema puede ejecutar.

### Las tres columnas que importan

El área de operaciones es la que más se usa, y su grilla de nivel 1 es la figura más conocida de eTOM. Tiene cuatro **columnas** (*verticals*), que siguen el ciclo de vida del cliente, y cuatro **filas** (*horizontals*), que van del cliente a la red:

- Las columnas son **soporte y preparación de operaciones** (*Operations Support & Readiness*), que deja todo listo para que el resto funcione, y las tres que importan: **cumplimiento** (*Fulfillment*), **aseguramiento** (*Assurance*) y **facturación** (*Billing*, que en las versiones recientes se llama *Billing & Revenue Management*, facturación y gestión de ingresos).
- Las filas son **la relación con el cliente** (*Customer Relationship Management*), **el servicio** (*Service Management & Operations*), **los recursos** (*Resource Management & Operations*) y **los proveedores y socios** (*Supplier/Partner Relationship Management*).

Las tres columnas se entienden mejor con la historia de Carmen:

| Columna | Pregunta | Con Carmen | Dónde se estudia |
|---|---|---|---|
| Cumplimiento | ¿El cliente recibió lo que compró? | El alta de «Hogar 500 + Voz»: del pedido `PC-48213` a la activación del viernes a las 11:05 | Capítulos 3 a 5, y el curso OSS |
| Aseguramiento | ¿El servicio sigue funcionando? | A los tres meses la luz de su **ONT** (*Optical Network Terminal*, la caja donde termina la fibra en su casa) se pone roja: un latiguillo pisado bajo el sillón | Cursos OSS, **NMS** (*Network Management System*, gestión de red) y ONT |
| Facturación | ¿Se cobró bien lo que se entregó? | La factura `FAC-0104821` del 8 de diciembre y el débito del 23 | Capítulos 6 a 11 |

Lo útil de la grilla es que **cada cruce de columna y fila tiene sus procesos**. El cruce de cumplimiento con la relación con el cliente es el **manejo de pedidos** (*Order Handling*); su nivel 3 incluye pasos como determinar la factibilidad del pedido, autorizar el crédito, emitir las órdenes, seguir el pedido, completarlo y cerrarlo, que son exactamente los del capítulo 5. El cruce de facturación con el servicio es la **guía y mediación del servicio** (*Service Guiding & Mediation*), la mediación del capítulo 6. Y el cruce de facturación con la relación con el cliente reúne la emisión de la factura, el cobro y la atención de consultas sobre ella, que son los capítulos 7, 9 y 10.

*Diagrama: **eTOM, del nivel 0 al nivel 2.** A la izquierda, el nivel 0: las tres áreas apiladas (estrategia, infraestructura y producto; operaciones; gestión de la empresa), con operaciones resaltada. Una lupa la abre a la derecha en el nivel 1: la grilla de cuatro columnas por cuatro filas. Las tres columnas que importan llevan su color: cumplimiento, aseguramiento y facturación. En cada casilla, el nombre corto de su proceso de nivel 2. Las casillas que son del BSS, las de la fila del cliente y la columna de facturación, están en color tierra; las de servicio y recursos, que opera el OSS, en azul. Abajo, el camino de Carmen: su alta recorre la columna de cumplimiento de arriba abajo y su factura, la de facturación de abajo arriba.* ([ver el diagrama](https://aaramirez.github.io/bss/02-tm-forum.html#02-diagrama-2))

Fíjate en una consecuencia de la figura: **el BSS no es una columna**. El BSS ocupa la fila del cliente en las tres columnas y casi toda la columna de facturación; el OSS ocupa las filas del servicio y los recursos. Por eso un pedido como el de Carmen cruza la frontera dos veces: baja por la columna de cumplimiento hasta la red y vuelve a subir con el aviso de «servicio activo».

> **Laboratorio interactivo: Explorador eTOM**
>
> Empieza en el nivel 0 y haz clic en un área para bajar al nivel 1. En la grilla de operaciones, haz clic en una casilla para ver sus procesos de nivel 2, qué sistemas del operador los ejecutan, qué áreas trabajan en ellos y qué le pasó a Carmen en ese proceso. Usa «Subir un nivel» para volver.
>
> Se usa en la página: https://aaramirez.github.io/bss/02-tm-forum.html#02-lab-1

## SID: el diccionario de datos

Si eTOM dice qué se hace, **SID** dice **con qué cosas** se hace: es el modelo de datos de referencia de la industria, un diccionario de **entidades** (*entities*), las cosas de las que un sistema guarda datos, con sus atributos y sus relaciones. El SID agrupa sus entidades en **dominios** (*domains*), que siguen las mismas filas de eTOM: el cliente, el producto, el servicio y el recurso, entre otros. Así, el proceso de eTOM y el dato de SID se encuentran en el mismo lugar del mapa.

Estas son las entidades que este curso usa todo el tiempo, con los datos de Carmen:

- **Parte** (*Party*): una persona (*Individual*) o una organización (*Organization*). Carmen Díaz, con su nombre y su documento, es una parte.
- **Rol de parte** (*Party Role*): el papel que una parte juega frente al operador. **Cliente** (*Customer*) es un rol: Carmen es la clienta 48214. La misma persona podría ser además empleada de Fibra Ejemplo o contacto técnico de la empresa donde trabaja, sin duplicar sus datos.
- **Cuenta** (*Account*), en especial la **cuenta de facturación** (*billing account*): a quién y cómo se le cobra. Carmen tiene la `CF-48214`, con su ciclo del día 8 y su débito automático.
- **Oferta de producto** (*Product Offering*) y **especificación de producto** (*Product Specification*): lo que está en la vitrina. La especificación dice qué es (Internet de 500/250 Mbps, una línea de voz); la oferta dice cómo se vende (nombre comercial, precio, promoción, permanencia). Las dos viven en el catálogo del capítulo 4.
- **Producto** (*Product*): la instancia que un cliente tiene. El «Hogar 500 + Voz» de Carmen, activo desde el 5 de diciembre, es un producto; el «Hogar 500 + Voz» de la vitrina es una oferta.
- **Pedido de producto** (*Product Order*): el pedido que crea, cambia o da de baja productos. El `PC-48213` es uno.
- **Servicio** (*Service*) y **recurso** (*Resource*): lo que la red entrega y con qué lo entrega. Del lado del servicio, el SID distingue el **CFS** (*Customer Facing Service*, servicio orientado al cliente), «el Internet de Carmen», del **RFS** (*Resource Facing Service*, servicio orientado al recurso), el servicio técnico que lo sostiene. Los recursos son el puerto, la ONT `EJMP0002D214`, la **VLAN** (*Virtual LAN*, red local virtual, la etiqueta que separa el tráfico de cada servicio) o el número de teléfono. Esta mitad es del OSS: el curso OSS la explica en su capítulo [«Producto, servicio y recurso»](https://aaramirez.github.io/oss/02-producto-servicio-recurso.html).

*Diagrama: **La cadena del SID con los datos de Carmen.** De izquierda a derecha, en dos zonas. En la zona del BSS, en color tierra: la parte (Carmen Díaz, persona), que juega el rol de cliente (48214), que tiene una cuenta de facturación (`CF-48214`) y un producto («Hogar 500 + Voz», activo desde el 5 de diciembre). Sobre el producto, en el catálogo, la oferta y la especificación de las que salió, y a su lado el pedido `PC-48213` que lo creó. En la zona del OSS, en azul: los dos servicios que ve el cliente (Internet y voz), los servicios técnicos que los sostienen (el acceso por fibra, la sesión de Internet y la línea de voz) y los recursos de la red (la ONT, el puerto `0/5/3` y la línea). Cada flecha lleva el verbo de la relación: «juega el rol de», «paga con», «tiene», «se realiza con», «usa».* ([ver el diagrama](https://aaramirez.github.io/bss/02-tm-forum.html#02-diagrama-3))

¿Para qué separar tanto? Para que los cambios de la vida real no rompan los datos. Si Carmen pide que la factura llegue a nombre de su pareja, cambia la cuenta, no la parte. Si se muda a Los Pinos, cambian los recursos, no su número de cliente. Si un día contrata un enlace para su negocio, tiene otra cuenta, y el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente, la ficha única de cada cliente) no crea «otra Carmen». El capítulo 3 vuelve sobre esta separación.

## Las Open APIs: interfaces con nombre y número

Las **Open APIs** del TM Forum son el acuerdo más concreto de todos, el que se puede probar con un programa. Una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es la puerta por la que un programa le pide algo a otro, con reglas fijas sobre qué se pide y qué se contesta. Hoy el TM Forum publica decenas, cada una con un número (`TMF` y tres cifras), un nombre y un archivo que describe todos sus campos.

Todas siguen el estilo **REST** (*Representational State Transfer*, transferencia de estado representacional): cada cosa del SID (un pedido, una factura, un cliente) es un **recurso** con su dirección web, y se trabaja con los verbos de **HTTP** (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto), el mismo de la web: `GET` para leer, `POST` para crear, `PATCH` para cambiar una parte y `DELETE` para borrar. Los datos viajan en **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript), texto con campos con nombre. Por ejemplo, `POST /productOrder` crea un pedido y `GET /customerBill/{id}` lee una factura.

Estas son las que usa el BSS, en el orden en que aparecen en el curso. Todas están publicadas en el repositorio público del TM Forum en GitHub:

| API | Nombre | Para qué | Capítulo |
|---|---|---|---|
| TMF632 | Party Management | Personas y organizaciones | 3 |
| TMF629 | Customer Management | El cliente, como rol de una parte | 3 |
| TMF666 | Account Management | Las cuentas, entre ellas las de facturación | 3 |
| TMF620 | Product Catalog Management | Ofertas, especificaciones y precios | 4 |
| TMF679 | Product Offering Qualification | ¿Se puede vender esta oferta a este cliente en esta dirección? | 5 |
| TMF648 y TMF663 | Quote Management, Shopping Cart | La cotización y el carrito | 5 |
| TMF622 | Product Ordering | El pedido comercial | 5 |
| TMF637 | Product Inventory | Los productos que cada cliente tiene | 5 |
| TMF635 | Usage Management | Los registros de uso | 6 |
| TMF678 | Customer Bill Management | Las facturas | 7 |
| TMF654 | Prepay Balance Management | El saldo de prepago | 8 |
| TMF676 y TMF670 | Payment Management, Payment Methods | Los pagos y los medios de pago | 9 |
| TMF641 | Service Ordering | La orden de servicio que el BSS le pasa al OSS | 5, y el curso OSS |

Así se ve, resumido, el pedido de Carmen tal como la web se lo manda a la gestión de pedidos con la TMF622. No hace falta leerlo entero: fíjate en que nombra a la cliente, la cuenta y la oferta, y en que cada línea lleva una acción.

```
POST /tmf-api/productOrderingManagement/v4/productOrder
{
  "channel": [{ "id": "WEB", "name": "web" }],
  "relatedParty": [{ "id": "48214", "role": "customer", "@referredType": "Customer" }],
  "billingAccount": { "id": "CF-48214" },
  "productOrderItem": [{
    "id": "1",
    "action": "add",
    "productOffering": { "id": "HOGAR-500-VOZ", "name": "Hogar 500 + Voz" },
    "itemTerm": [{ "name": "Permanencia", "duration": { "amount": 12, "units": "month" } }]
  }]
}
```

La gestión de pedidos contesta con un código `201` (*Created*, creado), el número que le asignó (`"id": "PC-48213"`) y el estado `acknowledged` (recibido). La especificación de la TMF622 fija la lista completa de estados posibles: además de `acknowledged`, `inProgress` (en curso), `completed` (completado), `rejected` (rechazado), `failed` (fallido) y `cancelled` (cancelado), entre otros. Cada vez que el pedido cambia de estado, la gestión de pedidos publica un **evento** (*event*), un aviso corto («el pedido `PC-48213` pasó a `completed`»), y quien se haya suscrito, como la web o el CRM, se entera sin tener que preguntar.

*Diagrama: **El alta de Carmen, API por API.** Seis participantes: la web, el catálogo, el CRM, la gestión de pedidos, el OSS y la facturación. El tiempo corre hacia abajo, en tres fases. En la venta (① a ④), la web lee la oferta del catálogo (TMF620), pregunta si se puede vender en la dirección de Carmen (TMF679), registra a la cliente y su cuenta en el CRM (TMF629 y TMF666) y crea el pedido (TMF622), que vuelve con `201` y el estado `acknowledged`. En la entrega (⑤ y ⑥), la gestión de pedidos le pide al OSS la orden de servicio (TMF641) y el OSS avisa con un evento cuando termina. En el cierre (⑦ y ⑧), el pedido pasa a `completed`, el producto queda en el inventario de productos (TMF637) y la facturación abre los cargos de Carmen; su factura se podrá leer luego con la TMF678. A la izquierda de cada flecha, el verbo HTTP; sobre ella, la API.* ([ver el diagrama](https://aaramirez.github.io/bss/02-tm-forum.html#02-diagrama-4))

Para que dos sistemas se entiendan no alcanza con el formato: también tienen que coincidir en **qué campos son obligatorios**. En la TMF622 versión 4, un pedido tiene que traer al menos una línea (`productOrderItem`), y cada línea, un `id` y una `action` válida (`add`, `modify`, `delete` o `noChange`). Todo lo demás es opcional en la norma, y cada operador decide qué más exige: Fibra Ejemplo, por ejemplo, no acepta un pedido sin cliente, sin cuenta de facturación o con una oferta que no esté en su catálogo. Pruébalo.

> **Laboratorio interactivo: Llamada a una Open API**
>
> Elige un pedido de ejemplo o escríbelo en el editor y envíalo con `POST /productOrder` a un servidor simulado de Fibra Ejemplo. Mira la respuesta: el código HTTP, el cuerpo en JSON y qué regla se cumplió o se rompió. Después borra un campo, cambia la acción o escribe una oferta que no existe, y compara los errores de la norma con los que agrega el operador.
>
> Se usa en la página: https://aaramirez.github.io/bss/02-tm-forum.html#02-lab-2

### Práctica (en la terminal): Mira por dentro el contrato de una factura

Vas a descargar la especificación pública de la TMF678, la API de facturas del cliente, y leer qué campos tiene una factura y por qué estados pasa. Solo descargas un archivo de texto a tu carpeta actual; no te conectas a ningún sistema de un operador.

```
# Windows (PowerShell)
curl.exe -sL -o tmf678.json https://raw.githubusercontent.com/tmforum-apis/TMF678_CustomerBill/main/TMF678-CustomerBill-v4.0.0.swagger.json
$d = Get-Content tmf678.json -Raw | ConvertFrom-Json
$d.definitions.CustomerBill.properties.PSObject.Properties.Name
$d.definitions.stateValue.enum
$d.paths.PSObject.Properties.Name

# macOS y Linux
curl -sL -o tmf678.json https://raw.githubusercontent.com/tmforum-apis/TMF678_CustomerBill/main/TMF678-CustomerBill-v4.0.0.swagger.json
python3 -c "import json; d=json.load(open('tmf678.json')); print(list(d['definitions']['CustomerBill']['properties']))"
python3 -c "import json; d=json.load(open('tmf678.json')); print(d['definitions']['stateValue']['enum'])"
python3 -c "import json; d=json.load(open('tmf678.json')); print(list(d['paths']))"
```

1. En la lista de campos de una factura (`CustomerBill`), busca los que ya viste en la factura de enero de Carmen del capítulo 1: el número (`billNo`), la fecha de emisión (`billDate`), el vencimiento (`paymentDueDate`), la cuenta (`billingAccount`), el período (`billingPeriod`), el monto sin y con impuestos (`taxExcludedAmount`, `taxIncludedAmount`) y lo que queda por pagar (`remainingAmount`).
2. Lee los estados de una factura: `new`, `onHold`, `validated`, `sent`, `partiallyPaid` y `settled`. Ordénalos como los viviría la factura `FAC-0104821`.
3. Mira las direcciones de la API: además de `/customerBill` aparecen `/appliedCustomerBillingRate`, que son las líneas de cargo, y `/customerBillOnDemand`, para pedir una factura fuera del ciclo. Borra el archivo al terminar.

**Qué observar:** la especificación es un contrato. Cualquier facturación que diga «cumplo la TMF678» tiene que poder entregar una factura con esos campos y esos estados, aunque por dentro la guarde como quiera. Los estados cuentan la vida de la factura que recorre este curso: se crea, se revisa (`onHold`, `validated`), se envía, se paga en parte o del todo. Si tu terminal muestra otros nombres, puede que el TM Forum haya publicado una versión nueva; el archivo de la versión 4.0.0 sigue en el mismo repositorio.

## ODA: el sistema armado por componentes intercambiables

Las Open APIs resuelven cómo se hablan dos sistemas, pero no cómo se arma el conjunto. **ODA** (*Open Digital Architecture*, arquitectura digital abierta) es la respuesta del TM Forum a esa pregunta: en lugar de comprar una gran suite que lo hace todo, el operador arma su BSS y su OSS con **componentes** (*components*) estándar, como los módulos de la casa prefabricada.

Un **componente ODA** es una pieza de software que se instala por separado y que **declara** qué APIs ofrece, de qué APIs depende, qué eventos publica y qué eventos escucha. Cada uno tiene un código `TMFC` y un nombre. Estos son algunos de la primera versión publicada de la lista, con la API principal que ofrecen:

| Componente | Qué hace | API que ofrece |
|---|---|---|
| TMFC028 Party Management | Personas y organizaciones | TMF632 |
| TMFC024 Billing Account Management | Cuentas de facturación | TMF666 |
| TMFC001 Product Catalog Management | El catálogo | TMF620 |
| TMFC003 Product Order Delivery Orchestration and Management | Lleva el pedido hasta el final | TMF622 |
| TMFC005 Product Inventory | Los productos de cada cliente | TMF637 |
| TMFC040 Product Usage Management | El uso | TMF635 |
| TMFC030 Bill Generation | Emite las facturas | TMF678 |
| TMFC029 Payment Management | Los pagos | TMF676 y TMF670 |
| TMFC007 Service Order Management | Las órdenes de servicio, ya en el OSS | TMF641 |

Los componentes se agrupan en **bloques funcionales** (*functional blocks*): la gestión de las partes (*Party Management*), el comercio (*Core Commerce*, el catálogo y los pedidos), la producción (*Production*, el servicio y los recursos, que son del OSS) y la inteligencia (*Intelligence Management*, el rendimiento y las fallas), entre otros. En esa versión de la lista, la facturación, las cuentas de facturación y los pagos (TMFC030, TMFC024 y TMFC029) caen en el bloque de las partes, y el uso (TMFC040), en el de comercio. En la figura los juntamos en una franja «de ingresos» para leerlos juntos: es una agrupación de este curso, no un bloque del TM Forum.

Los componentes corren sobre el **Canvas** (lienzo), la base común de la casa: una plataforma en la nube que lee lo que cada componente declara y le prepara lo que necesita, como la puerta de entrada de sus APIs, la identidad y los permisos, y el registro de lo que pasa. El TM Forum publica una implementación de referencia del Canvas como código abierto, que corre sobre Kubernetes.

*Diagrama: **Un BSS armado con componentes ODA.** Abajo, una franja ancha: el Canvas, con sus servicios comunes (puerta de entrada de las APIs, identidad y permisos, registro y vigilancia, y eventos entre componentes). Encima, los componentes como bloques, agrupados por bloque funcional: partes (TMFC028 y TMFC024), comercio (TMFC001, TMFC003 y TMFC005), ingresos (TMFC040, TMFC030 y TMFC029, una agrupación del curso) y, en azul y aparte, producción (TMFC007), que es del OSS. Cada componente muestra arriba el enchufe de la API que ofrece. Las líneas punteadas son las dependencias: el componente del pedido usa el catálogo y el inventario de productos, y le pide la orden de servicio a producción. Arriba, un componente del catálogo de otro proveedor espera para reemplazar al actual: encaja porque ofrece la misma TMF620.* ([ver el diagrama](https://aaramirez.github.io/bss/02-tm-forum.html#02-diagrama-5))

La promesa es atractiva: si el catálogo de un proveedor no sirve, se lo reemplaza por el de otro que ofrezca la misma TMF620, y el resto no se entera. En la práctica, ODA es un objetivo hacia el que se avanza por partes. Muchos operadores tienen una suite grande que ofrece algunas Open APIs hacia afuera, y unos pocos componentes ODA a su alrededor. El capítulo 12 discute cuándo conviene una suite y cuándo los componentes, y el curso [Arquitectura de sistemas de un telco](https://aaramirez.github.io/arquitectura-de-sistemas-telco/temario.html) pone a ODA junto a los otros marcos de arquitectura.

### Práctica (en el navegador): Lee la ficha de un componente ODA

El TM Forum publica en GitHub las fichas de sus componentes ODA. Vas a abrir la del componente que emite las facturas y ver qué APIs ofrece y de cuáles depende. Solo se lee en el navegador, sin registro.

1. Abre la carpeta del componente [TMFC030 Bill Generation](https://github.com/tmforum-rand/TMForum-ODA-Ready-for-publication/tree/v1.0.0/TMFC030-BillGeneration) y entra en `Specification`.
2. Abre el archivo `.yaml` y busca la sección `coreFunction`. Dentro, `exposedAPIs` son las APIs que el componente ofrece y `dependentAPIs`, las que necesita de otros.
3. Anota qué API ofrece y busca entre las que necesita las de la tabla de este capítulo: ¿de dónde saca el componente las cuentas, los datos de la persona, los pagos y los productos de cada cliente?
4. Vuelve a la [lista de carpetas](https://github.com/tmforum-rand/TMForum-ODA-Ready-for-publication/tree/v1.0.0) y abre la ficha de otro componente, como `TMFC001-ProductCatalogManagement`, para comparar.

**Qué observar:** el componente de facturación ofrece la TMF678 y depende de varias APIs de otros componentes, entre ellas la de cuentas (TMF666), la de partes (TMF632), la de pagos (TMF676) y la de inventario de productos (TMF637): para emitir la factura de Carmen necesita saber a qué cuenta cobrar, a nombre de quién, qué pagó y qué productos tiene. La ficha es un contrato hacia los dos lados: lo que el componente promete y lo que necesita que le den. Si la versión que abres es más nueva, los nombres pueden haber cambiado un poco; la carpeta `v1.0.0` es la que se cita aquí.

## Cómo usar los marcos en una licitación o en un proyecto de integración

Los marcos rinden más cuando hay que comprar o integrar algo. Imagina que Fibra Ejemplo decide reemplazar su facturación. Sin marcos, cada proveedor presenta su producto con su propio vocabulario, y comparar cinco ofertas es comparar cinco idiomas. Con los marcos, el operador escribe el pedido en el idioma común:

1. **El alcance, con eTOM.** «El sistema debe cubrir los procesos de nivel 2 de la columna de facturación en la fila del cliente: emisión de la factura, gestión de pagos y cuentas por cobrar, y atención de consultas sobre la factura». Así no quedan huecos entre dos proveedores ni procesos que nadie compró.
2. **Los datos, con SID.** «El sistema debe distinguir parte, cliente y cuenta de facturación, y permitir varias cuentas por cliente». Esa sola frase descarta a los sistemas que mezclan la persona con la cuenta.
3. **Las interfaces, con las Open APIs.** «El sistema debe ofrecer la TMF678 versión 4 o superior, y consumir la TMF666 y la TMF635». Conviene pedir la versión exacta y, si existe, el certificado de **conformidad** (*conformance*), la prueba del TM Forum que comprueba que una API cumple la especificación.
4. **La arquitectura, con ODA.** «Se valorará que el sistema se entregue como componentes ODA que puedan reemplazarse por separado».

Con eso se arma una **matriz de cumplimiento** (*compliance matrix*): una tabla donde cada proveedor responde, requisito por requisito, si lo cumple con el producto estándar, con una configuración, con un desarrollo a medida o no lo cumple. La matriz hace visible lo que el folleto esconde: un proveedor que «cumple TM Forum» en todo, pero con desarrollo a medida en la mitad de las filas, es un proyecto largo disfrazado de producto.

En un **proyecto de integración** los marcos se usan hacia adentro. Antes de conectar la web nueva con la gestión de pedidos, los equipos acuerdan el **contrato** (*contract*): qué API, qué versión, qué campos exige Fibra Ejemplo y qué significa cada valor. Cada dato propio (el ciclo de la cuenta, la permanencia de la oferta) se ubica en su lugar del SID, y lo que la norma no trae se agrega como **extensión**, con los mecanismos que la API prevé, como las características (*characteristics*) o el campo `@type`.

> **En la práctica.** Cuando un proveedor diga «cumplimos con TM Forum», haz tres preguntas. ¿Qué APIs, con número y versión? ¿Las ofrece el producto estándar o se desarrollan para este proyecto? ¿Qué campos opcionales de esas APIs soporta y cuáles ignora? Las respuestas cambian el plazo y el costo de una integración más que cualquier diapositiva.

## Lo que los marcos no resuelven

Los marcos son un idioma, no una receta. Hay decisiones que ninguna norma toma por el operador, y conviene tenerlas claras para no esperar de eTOM o de una API lo que no pueden dar:

- **El negocio.** Qué se vende y a qué precio, cuántos ciclos hay y en qué días cortan (en Fibra Ejemplo, los días 1, 8, 15 y 22), cuántos días de gracia se dan. eTOM dice que existe la cobranza; no dice si se suspende el día 15 o el 30.
- **La fuente de verdad.** El SID dice qué es un precio, pero no en qué sistema vive el precio de Fibra Ejemplo. Esa decisión, la del capítulo 1, es del operador.
- **Lo local.** Los impuestos, la factura electrónica, la protección de datos y las reglas del regulador cambian de país en país, y los marcos los tratan en términos generales.
- **Los detalles de la API.** Dos sistemas que ofrecen la misma TMF622 pueden no entenderse si uno usa la versión 4 y el otro la 5, o si cada uno pone la permanencia en un campo opcional distinto. La API acorta la integración; no la elimina.
- **Las personas.** Comprar un sistema «alineado con eTOM» no cambia cómo trabaja cobranza: si el proceso real no se redefine, el sistema nuevo repite los vicios del viejo.

> **Un caso real.** Un operador FTTH de la región licitó una facturación nueva y eligió al proveedor que respondía «cumple» en todas las filas de TM Forum. Al integrar, apareció el problema: el CRM usaba la versión 4 de las APIs y la facturación, la 5, y cada uno guardaba la cuenta de facturación de los clientes con más de un servicio de una forma distinta. Hubo que escribir un traductor entre los dos, justo lo que los marcos prometían evitar, y el proyecto se alargó varios meses. En la licitación siguiente, el operador pidió la versión exacta de cada API, un ejemplo real de pedido y de respuesta, y una prueba de integración antes de firmar.

## Las APIs de servicio y de recurso, en el curso OSS

Este capítulo se detiene donde termina el BSS. El pedido comercial de Carmen cruza la frontera como una **orden de servicio** (*service order*) con la TMF641, y antes de venderle, la pregunta «¿se puede dar este servicio en esta dirección?» la contesta el OSS con la TMF645 (*Service Qualification*), que el BSS usa por detrás de su propia TMF679. Del otro lado de la frontera hay más APIs: la del catálogo de servicios (TMF633), las de inventario de servicios y de recursos (TMF638 y TMF639), la de órdenes de recursos (TMF652) y la de activación (TMF640), entre otras. Las usa y las explica el curso [OSS: los sistemas que operan la red](https://aaramirez.github.io/oss/temario.html), que sigue la orden `OS-77120` de Carmen hasta la red. El marco es el mismo; cambia la fila de eTOM y el dominio del SID.

La idea con la que cierra este capítulo es la que hace posible todo lo demás del curso: **usar el idioma de la industria hace que los sistemas, los proveedores y las áreas se entiendan sin traductor.**

### Pruébate

- **¿Qué pregunta responde cada marco: eTOM, SID, Open APIs y ODA?**
  Respuesta: eTOM: qué procesos tiene un operador. SID: con qué datos trabaja y cómo se relacionan. Las Open APIs: cómo se piden las cosas los sistemas entre sí. ODA: cómo se arma el conjunto con componentes intercambiables.
- **¿Cuáles son las tres columnas de operaciones de eTOM que más importan y qué preguntan?**
  Respuesta: Cumplimiento (¿el cliente recibió lo que compró?), aseguramiento (¿el servicio sigue funcionando?) y facturación (¿se cobró bien lo que se entregó?).
- **En el SID, ¿por qué «cliente» es un rol y no una persona?**
  Respuesta: Porque la persona (la parte) puede jugar varios papeles frente al operador, como cliente, empleada o contacto de una empresa, sin duplicar sus datos. El cliente es uno de esos roles.
- **¿Qué diferencia hay entre una oferta de producto y un producto?**
  Respuesta: La oferta está en el catálogo: es lo que se vende, con su nombre, precio y condiciones. El producto es la instancia que un cliente tiene: el «Hogar 500 + Voz» de Carmen, activo desde el 5 de diciembre.
- **¿Qué campos son obligatorios en un pedido TMF622 versión 4, y quién agrega las demás exigencias?**
  Respuesta: Al menos una línea (`productOrderItem`), y en cada línea un `id` y una `action` válida. El resto lo exige cada operador según sus reglas, como el cliente, la cuenta o que la oferta exista en su catálogo.
- **Un proveedor dice que su sistema «cumple TM Forum». ¿Qué tres preguntas le harías?**
  Respuesta: Qué APIs, con número y versión; si vienen en el producto estándar o se desarrollan a medida; y qué campos opcionales soporta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Kubernetes y por qué la implementación de referencia del Canvas de ODA corre sobre él?
   Pista: busca «Kubernetes operator» y «ODA Canvas reference implementation».
2. ¿Qué es la especificación OpenAPI (antes Swagger) y qué diferencia hay entre los archivos `.json` de la versión 4 de las APIs del TM Forum y los `.oas.yaml` de la versión 5?
3. ¿Qué es BPMN y cómo se usa para dibujar en detalle un proceso de nivel 3 o 4 de eTOM?
   Pista: busca «Business Process Model and Notation».
4. ¿Qué relación hay entre eTOM e ITIL, el marco de buenas prácticas para gestionar servicios de tecnología?
   Pista: busca «eTOM ITIL alignment».
5. ¿Cómo aprueba la UIT-T una recomendación como la M.3050 y quién participa?
   Pista: busca «UIT-T Comisión de Estudio 2» y «procedimiento de aprobación de recomendaciones».

### Para saber más

- [OSS y BSS: el mapa de los sistemas de un telco, capítulo 33 de Cómo funciona un telco](https://aaramirez.github.io/telco/33-oss-y-bss.html) · lectura
- [Enhanced Telecom Operations Map, eTOM (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Enhanced_Telecom_Operations_Map) · lectura
- [UIT-T M.3050.1: el eTOM como recomendación (UIT)](https://www.itu.int/rec/T-REC-M.3050.1) · norma
- [Las Open APIs del TM Forum en GitHub (inglés)](https://github.com/tmforum-apis) · norma
- [ODA Canvas: implementación de referencia (TM Forum, inglés)](https://github.com/tmforum-oda/oda-canvas) · herramienta
