# BSS: los sistemas del negocio del operador

> Cómo un operador de telecomunicaciones convierte una red en un negocio: el CRM, el catálogo de productos, el pedido, la mediación, la facturación, el prepago y el postpago, los pagos, la cobranza y el aseguramiento de ingresos, ordenados con los marcos de TM Forum (eTOM, SID y Open APIs).

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/bss/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones y sus laboratorios. Está en revisión: todavía puede cambiar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/temario.html.

## Parte 1 · El mapa del negocio

Qué hace el BSS, dónde termina y empieza el OSS, y el idioma común que la industria usa para ordenarlo.

### 01. Del botón «Contratar» al dinero en el banco: qué es el BSS

Los sistemas que se ocupan del cliente, el producto y el dinero, y el recorrido de una clienta por todos ellos.

- La analogía de la tienda: vitrina, ficha del cliente, carrito, caja y auditoría
- El mapa en una página: el resumen de «Cómo funciona un telco» y dónde encaja este curso
- BSS, OSS y NMS: el BSS conoce al cliente y al dinero; la red la opera el OSS (curso OSS) y la vigila el NMS (curso NMS)
- Las piezas: CRM, catálogo, pedidos, mediación, facturación, pagos, cobranza y aseguramiento de ingresos
- Quién usa cada pieza: ventas, atención, finanzas, cobranza, mercadeo y auditoría
- La clienta y el operador ficticios que recorren el curso

**Laboratorios**

- ¿Qué sistema guarda este dato?: arrastra quince datos (la dirección, el precio del plan, el saldo, la fecha de corte, el puerto de la OLT…) al sistema que es su fuente de verdad
- El mes de una clienta: avanza día por día y mira qué sistema actúa en cada evento, de la venta al pago

**Lo que te llevas:** Cada dato del negocio tiene un solo sistema dueño; saber cuál es evita la mitad de los errores.

### 02. El idioma común de la industria: TM Forum, eTOM, SID y Open APIs

Un mapa de procesos, un diccionario de datos y un catálogo de interfaces que permiten comparar, comprar e integrar sistemas sin inventar todo de nuevo.

- Qué es TM Forum y por qué un operador pequeño también lo usa
- eTOM: el mapa de procesos en niveles, y las tres columnas que importan (cumplimiento, aseguramiento y facturación)
- SID: el diccionario de datos (parte, cliente, producto, servicio y recurso)
- Las Open APIs: interfaces REST con nombre y número (catálogo, pedido, cliente, factura, pago)
- ODA (*Open Digital Architecture*): el sistema armado por componentes intercambiables
- Cómo usar los marcos en una licitación o en un proyecto de integración
- Lo que los marcos no resuelven: siguen haciendo falta decisiones propias
- Las APIs de servicio y de recurso se usan en el curso OSS; aquí está el marco completo

**Laboratorios**

- Explorador eTOM: haz clic en un proceso, baja de nivel y mira qué sistemas y áreas del operador participan
- Llamada a una Open API: arma un pedido en el editor, envíalo a un servidor simulado y mira la respuesta y los errores de validación cuando falta un campo

**Lo que te llevas:** Usar el idioma de la industria hace que los sistemas, los proveedores y las áreas se entiendan sin traductor.

## Parte 2 · El cliente, el producto y el pedido

Antes de facturar hay que saber a quién, qué se le vende y qué pidió exactamente.

### 03. El CRM: la ficha única del cliente

Titular, cuentas, servicios y contactos ordenados en una jerarquía, con la historia completa de cada relación.

- Persona, cliente, cuenta de facturación y servicio: cuatro cosas distintas que se confunden
- Jerarquías: el hogar con varios servicios y la empresa con cien sucursales
- Identidad, documentos y evaluación de crédito antes de vender
- La vista de 360 grados: interacciones, pedidos, facturas y reclamos en una pantalla
- Prospectos, embudo de ventas y campañas
- Consentimientos y protección de datos personales
- Clientes duplicados y calidad del dato: el costo de no cuidarla
- El CRM a fondo (canales, campañas y analítica) está en «Sistemas CRM»; la atención, en «Cómo funciona un call center», y el ticket técnico, en el curso NMS

**Laboratorios**

- Arma la jerarquía: crea un titular con dos cuentas y tres servicios, mueve un servicio de cuenta y mira qué factura cambia
- Fichas duplicadas: fusiona tres registros de la misma persona y mira qué historia se conserva y cuál se pierde

**Lo que te llevas:** Separar persona, cuenta y servicio es lo que permite facturar bien a un hogar y a una empresa con el mismo sistema.

### 04. El catálogo de productos: lo que se vende y cómo se arma

Especificaciones, ofertas, precios, paquetes, promociones y reglas: el lugar donde mercadeo define el negocio sin pedir un desarrollo.

- Especificación de producto y oferta comercial: el qué y el cómo se vende
- Precios: cargos únicos, recurrentes y por uso
- Paquetes y convergencia: Internet, TV y voz en una sola oferta
- Reglas de elegibilidad y compatibilidad: quién puede comprar qué y con qué
- Promociones, descuentos y permanencia, siempre con fecha de fin
- Versiones y ciclo de vida: lanzar, vender, dejar de vender y los clientes que se quedan en planes viejos
- Del producto comercial al servicio técnico: el catálogo de servicios es del curso OSS
- Tiempo de lanzamiento: lo que cuesta un plan nuevo con un buen catálogo y con uno malo

**Laboratorios**

- Diseña un plan: combina velocidad, precio, permanencia y promoción, y mira la oferta resultante y las reglas con las que choca
- Planes viejos: deja de vender un plan y mira cuántos clientes quedan en él, cuánto ingreso representan y qué caminos de migración tienen

**Lo que te llevas:** Un catálogo bien hecho convierte un plan nuevo en configuración, no en un proyecto.

### 05. El pedido comercial: de la venta a la orden

Cotizar, validar, contratar y entregarle al OSS una orden clara, sin que el pedido se trabe en el camino.

- Cotización y carrito: lo que el vendedor arma con el cliente
- Validaciones antes de aceptar: factibilidad (la responde el OSS), crédito y documentos
- El pedido y sus estados: borrador, enviado, en curso, completado o cancelado
- Tipos de pedido: alta, cambio de plan, servicio adicional, mudanza, suspensión voluntaria y baja
- Descomponer: del producto vendido a los servicios que pide; el viaje técnico sigue en el curso OSS
- Pedidos trabados: rechazos, bandejas manuales y reprocesos
- Contrato, permanencia y seguimiento para el cliente

**Laboratorios**

- Pedido en vivo: avanza un alta por sus estados, provoca un rechazo de factibilidad y mira qué recibe el vendedor y qué el cliente
- Tipos de pedido: elige alta, cambio de plan, mudanza o baja, y mira qué pasos se agregan o desaparecen

**Lo que te llevas:** Un pedido completo y validado en la venta ahorra visitas fallidas y reclamos semanas después.

## Parte 3 · Del uso a la factura

Contar lo que se usó, ponerle precio y convertirlo en una factura que el cliente entiende, cobrando antes o después.

### 06. Mediación y tarificación: contar lo que se usó y ponerle precio

Los registros de uso que salen de la red se recogen, se limpian y se valoran antes de llegar a la factura.

- El registro de uso: llamadas, sesiones y consumo de datos (CDR, xDR y la contabilidad de RADIUS, explicada en el curso BNG)
- Mediación: recolectar, validar, normalizar, quitar duplicados y enriquecer
- Tarificación: tarifas, franjas horarias, bolsas y excedentes
- Cobro en línea frente a cobro fuera de línea: descontar en el momento o al cierre
- Internet de tarifa plana: dónde sí importa el uso (voz, excedentes, IP fija, enlaces de empresa)
- Registros perdidos, duplicados o tardíos: dinero que se pierde o que se cobra dos veces

**Laboratorios**

- Planta de mediación: deja pasar un lote de registros, mete uno duplicado y uno corrupto, y mira qué sale y qué queda en cuarentena
- Tarificador: cambia la tarifa, la franja y la bolsa del plan, y mira el cargo de cada llamada

**Lo que te llevas:** Lo que no se mide bien no se cobra bien: la mediación es la aduana entre la red y la factura.

### 07. La facturación: ciclos, prorrateos y la factura que se entiende

Cómo corre un ciclo, cómo se calcula un cambio de plan a mitad de mes y por qué una factura clara evita llamadas.

- Ciclos de facturación y fechas de corte: por qué no todos facturan el mismo día
- Cobrar por adelantado o por mes vencido
- Prorrateo en altas, cambios de plan y bajas
- Impuestos y factura electrónica, en términos generales
- Ajustes, notas de crédito y disputas
- Correr un ciclo: volúmenes, pruebas y la factura de muestra antes de emitir
- Una factura que se entiende: diseño y los reclamos más comunes

**Laboratorios**

- Prorrateo: Elena sube de plan el día 15; mueve la fecha y el precio y mira cada línea de su próxima factura
- Corre el ciclo: lanza un ciclo con errores de datos escondidos, revisa la muestra y decide si se emite

**Lo que te llevas:** El ciclo se prueba antes de emitir: corregir una factura cuesta mucho más que revisarla.

### 08. Prepago y postpago por dentro: saldo, recargas y crédito

Cobrar antes o después cambia los sistemas, el flujo de caja y la forma de cortar.

- La analogía del gimnasio: membresía mensual o pase por días
- La billetera del cliente: saldo en dinero, en días y en datos
- Recargas: comercios, apps, agentes y pasarelas
- Vigencia y vencimiento: qué pasa con el saldo que no se usó
- Límite de crédito y planes mixtos
- Para finanzas: ingreso diferido y flujo de caja en cada modelo
- Quién decide el corte en prepago: el cobro en línea, sin pasar por cobranza

**Laboratorios**

- Billetera: recarga, consume y deja vencer el saldo, y mira cuándo y cómo se corta el servicio
- ¿Prepago o postpago?: mueve la mezcla de clientes y mira el flujo de caja, la mora y las bajas

**Lo que te llevas:** El modelo de cobro decide quién asume el riesgo: en prepago el cliente paga antes, en postpago el operador presta.

## Parte 4 · El dinero que entra y el que se escapa

Cobrar, aplicar cada pago a su cliente, recuperar la mora sin perder clientes y cerrar las fugas.

### 09. Pagos y conciliación: que cada pago llegue a su cliente

Medios de pago, aplicación a facturas y conciliación con el banco: el camino del dinero hasta reconectar al cliente.

- Medios de pago: efectivo en agentes, transferencias, tarjetas, débito automático y billeteras
- Las pasarelas a fondo están en «Pasarelas de pago»; aquí, lo que el BSS hace con el pago
- Aplicar el pago: la factura más vieja primero, pagos parciales y anticipos
- Conciliar con el banco: archivos, referencias y diferencias
- Pagos huérfanos y pagos dobles
- Del pago a la reconexión: el evento que dispara la orden al OSS
- Cuentas por cobrar y el sistema contable (el ERP, en «Sistemas ERP»)

**Laboratorios**

- Concilia el día: cruza el archivo del banco con los pagos registrados y resuelve los huérfanos y los dobles
- Del pago a la reconexión: compara la integración en línea con la de archivos por lotes y mira cuántos minutos o horas espera el cliente

**Lo que te llevas:** Un pago que no se concilia es un cliente que pagó y sigue cortado.

### 10. Cobranza y mora: recuperar sin perder al cliente

Antigüedad de la deuda, estrategias por segmento, avisos, suspensión y acuerdos de pago.

- La antigüedad de la deuda: 30, 60 y 90 días
- Estrategias por segmento y por riesgo: no todos los morosos son iguales
- Avisos antes de suspender: SMS, WhatsApp, correo y notificación en la app
- Suspender: el BSS decide, la red ejecuta (la mecánica está en el capítulo 44 de «Cómo funciona un telco» y en el curso BNG)
- Promesas y acuerdos de pago
- Castigo de cartera y agencias externas
- Los modelos que predicen el no pago son tema de Datos e IA; aquí, cómo se usan sus resultados
- Indicadores: morosidad, recuperación, llamadas por corte y bajas después de un corte

**Laboratorios**

- Diseña la cobranza: elige días de gracia, avisos y forma de suspender, y mira la recuperación, las llamadas y las bajas
- Cartera por antigüedad: cambia la política y mira cómo se mueve la deuda entre los tramos de 30, 60 y 90 días

**Lo que te llevas:** Cobrar bien es cobrar temprano y con el canal correcto; cortar es la última herramienta, no la primera.

### 11. Aseguramiento de ingresos y fraude: las fugas del negocio

Clientes activos que nadie factura, descuentos que nunca vencen y fraudes: cómo se detectan cruzando sistemas.

- Dónde se escapa el dinero: activo sin facturar, facturado sin cobrar y descuentos eternos
- Cruzar la red con el negocio: inventario del OSS contra suscripciones del BSS
- Controles, indicadores de fuga y quién responde por cada uno
- Fraude de suscripción e identidad, y fraude interno
- El fraude telefónico se explica en el capítulo 22 de «Cómo funciona un telco»
- Cambios de precio y de catálogo: la fuga que se crea sola
- Auditorías y cómo prepararse

**Laboratorios**

- Encuentra la fuga: cruza tres listas (la red, el CRM y la facturación) y encuentra a los clientes activos sin factura y a los facturados sin servicio
- Cuánto se pierde: mueve el porcentaje de fuga y el ingreso promedio, y mira el impacto en un año

**Lo que te llevas:** Las fugas viven entre sistemas: se encuentran cruzando listas, no mirando una sola.

## Parte 5 · Arquitectura y cambio

Cómo se arma, se integra y se reemplaza un BSS sin dejar de facturar un solo mes.

### 12. La arquitectura del BSS: comprar, construir e integrar

Suites convergentes, componentes, APIs y eventos, y la pregunta de siempre: quién es la fuente de verdad.

- Suite convergente frente a componentes: ventajas y riesgos (el mapa de todos los sistemas, en «Arquitectura de sistemas de un telco»)
- Integraciones punto a punto, bus de integración y eventos
- Datos maestros: la fuente de verdad del cliente, el producto y el precio
- Del operador pequeño al grande: plataformas de gestión de ISP y suites de la industria como ejemplos
- En la nube o en casa: costos, control y cumplimiento
- Seguridad de los datos del cliente; los datos de tarjeta, en «Pasarelas de pago»

**Laboratorios**

- Mapa de integraciones: el aviso del pedido de Carmen; elige llamada directa o evento, pon la facturación en mantenimiento o repite el aviso, y mira qué dice su primera factura
- La fuente de verdad: cambia un precio en dos sistemas a la vez y mira qué factura sale

**Lo que te llevas:** Una arquitectura sana tiene un dueño por dato y contratos claros entre sistemas.

### 13. Migrar el BSS sin dejar de facturar

El proyecto más temido de un operador: mover clientes, saldos y facturas a un sistema nuevo sin que nadie lo note.

- Por qué se migra y por qué tantos proyectos fracasan
- Estrategias: todo de una vez, por segmentos o en convivencia
- Migrar datos: limpiar, mapear y conciliar
- Facturación en paralelo y comparación factura por factura
- El fin de semana del cambio y el plan de vuelta atrás
- Indicadores de éxito: reclamos, facturas corregidas y recaudación

**Laboratorios**

- Elige la estrategia: según el tamaño del operador y el riesgo aceptado, mira el plazo, el costo y el peor caso de cada estrategia
- Paralelo: compara las facturas del sistema viejo y del nuevo, y clasifica cada diferencia como error, mejora o redondeo

**Lo que te llevas:** Una migración se gana en los datos y en el paralelo, no en el día del cambio.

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

---

# El CRM: la ficha única del cliente

*Cuando Carmen llama por su primera factura, la agente ve en una sola pantalla quién es, qué contrató, qué pidió, qué le facturaron y qué habló antes con el operador. Este capítulo abre esa pantalla: la jerarquía de persona, cliente, cuenta y servicio que la ordena, los permisos que guarda y el costo de tener a la misma persona dos veces.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/03-crm.html.

Es martes 9 de diciembre, 10:15 de la mañana, en Contacto Uno, el centro de contacto que atiende a Fibra Ejemplo. Lucía, agente de la cola de Fibra Ejemplo, contesta una llamada: «Hola, soy Carmen Díaz. Contraté la fibra el miércoles pasado y ayer me llegó la primera factura. Dice US$42,90, y en la web me ofrecieron 39 dólares. ¿Qué me están cobrando?».

Lucía escribe el nombre de Carmen en el buscador. La pantalla le muestra dos resultados: «Carmen Diaz», sin tilde, un registro de una campaña de noviembre, y «Carmen Díaz», clienta 48214. Elige el segundo y, en un segundo, tiene delante todo: la dirección de la casa 214 de Las Acacias, el plan «Hogar 500 + Voz», el pedido `PC-48213` completado el viernes, la factura `FAC-0104821` emitida el lunes y la **ONT** (*Optical Network Terminal*, la caja donde termina la fibra en la casa) en línea. Le explica a Carmen de dónde sale cada cifra, anota el motivo de la llamada y cuelga en cuatro minutos.

Esa pantalla es el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), la ficha única del cliente. Este capítulo la abre por dentro, y explica también por qué apareció aquel registro sin tilde.

*Diagrama: **Persona, cliente, cuenta y servicio: la ficha de Carmen.** Cuatro niveles, de arriba abajo, cada uno con su color y su pregunta. Arriba, la persona (quién es): Carmen Díaz, con su documento, su correo y su celular. Debajo, el cliente (qué relación tiene con el operador): 48214, clienta desde el 3 de diciembre. Más abajo, la cuenta de facturación (a quién y cómo se le cobra): `CF-48214`, ciclo del día 8, débito automático y factura al correo. Abajo del todo, los servicios contratados (qué usa y dónde): Internet de 500 megas y la línea `(02) 555-0148`, los dos en la casa 214 de Las Acacias. A la derecha de cada nivel, qué cambia en ese nivel y qué no cuando Carmen se muda, cuando otra persona paga o cuando agrega un servicio.* ([ver el diagrama](https://aaramirez.github.io/bss/03-crm.html#03-diagrama-1))

## Persona, cliente, cuenta de facturación y servicio: cuatro cosas distintas

> **Imagínalo así.** Piensa en el colegio de tus hijos. Están las **personas**: el alumno, su madre, su padre, cada uno con su nombre y su documento. Está la **familia matriculada**, que es la relación con el colegio: desde cuándo está, en qué situación, con qué historia. Está **quien paga la mensualidad**: puede ser la madre, el padre o la abuela, y es a quien le llega el recibo, con su forma de pago. Y está **lo que usa cada alumno**: el curso, el transporte, el almuerzo. Si la familia se muda, cambia el transporte, no la matrícula. Si la abuela empieza a pagar, cambia el recibo, no el alumno.

Un operador ordena su ficha de la misma manera, en cuatro niveles que en el día a día se confunden y que el sistema mantiene separados:

- La **persona** (*individual*) o la **organización** (*organization*): alguien que existe fuera del operador, con su nombre, su documento y sus medios de contacto. En el lenguaje de la industria las dos son una **parte** (*party*), cualquier persona u organización con la que el operador se relaciona.
- El **cliente** (*customer*): el papel que esa parte cumple cuando contrata. A esto se le dice **rol** (*party role*): la misma persona puede ser clienta, contacto de la cuenta de su madre o empleada del operador, y cada papel es un registro distinto que apunta a la misma persona. El cliente tiene un estado (activo, suspendido, dado de baja), una fecha de alta y una historia.
- La **cuenta de facturación** (*billing account*): a quién se le cobra y cómo. Guarda el ciclo, el medio de pago, la dirección o el correo donde llega la factura y el saldo. Un cliente puede tener una o varias.
- El **servicio contratado**, que el catálogo llama **producto** (*product*): cada cosa que el cliente usa, con su plan, su precio, su dirección de instalación y su fecha de inicio. Cuelga de una cuenta, que es la que lo paga.

En la ficha de Carmen, los cuatro niveles se ven así. La persona es Carmen Díaz, con un documento de identidad ficticio, su correo y su celular. La clienta es la 48214, activa desde el 3 de diciembre. La cuenta es `CF-48214`: ciclo del día 8, vencimiento el 23, débito automático con tarjeta y factura electrónica al correo. Y su producto es «Hogar 500 + Voz», que en la casa 214 de Las Acacias se traduce en dos servicios: el Internet de 500 megas y la línea fija `(02) 555-0148`. Del puerto, la ONT o la **VLAN** (*Virtual LAN*, red local virtual, la etiqueta que separa el tráfico de cada servicio), el CRM no sabe nada: eso es del inventario del **OSS** (*Operations Support Systems*, los sistemas que operan la red).

¿Por qué tanto cuidado? Porque cada cosa que le pasa a un cliente toca **un solo nivel**, y si el sistema los mezcla, cada cambio se vuelve un trámite:

| Qué pasa | Qué nivel cambia | Qué queda igual |
|---|---|---|
| Carmen se muda a Los Pinos con su mismo número | El servicio: la dirección de instalación | La persona, la clienta, la cuenta y su historia |
| Su hijo empieza a pagar con su tarjeta | La cuenta: el medio de pago (o una cuenta nueva a nombre de él) | Los servicios: ni un segundo sin Internet |
| Carmen agrega una IP fija | El servicio: un producto más en la misma cuenta | La persona, la clienta y la cuenta |
| Carmen cambia de correo | La persona: un medio de contacto | Todo lo demás |
| Carmen le traspasa el contrato a su hermana | El cliente: la titularidad pasa a otra persona | El servicio en la casa, si así se pacta |

Un sistema que guarda todo en una sola fila obliga a dar de baja y de alta para mudar a alguien y pierde la historia en cada traspaso.

La industria fijó estos niveles en su diccionario de datos, el **SID** (*Shared Information/Data model*, modelo compartido de información y datos) de TM Forum, que el [capítulo 2](https://aaramirez.github.io/bss/02-tm-forum.html) presenta. Sus interfaces públicas los separan en tres **APIs** (*Application Programming Interfaces*, interfaces de programación): la TMF632 para las partes, la TMF629 para los clientes y la TMF666 para las cuentas. Míralas por dentro.

### Práctica (en la terminal): Mira cómo la industria separa persona, cliente y cuenta

Vas a descargar tres especificaciones públicas de TM Forum (persona, cliente y cuenta) y listar los campos de cada molde. Solo descargas tres archivos de texto a tu carpeta actual.

```
# Windows (PowerShell)
curl.exe -sL -o tmf632.json https://raw.githubusercontent.com/tmforum-apis/TMF632_PartyManagement/main/TMF632-Party-v4.0.0.swagger.json
curl.exe -sL -o tmf629.json https://raw.githubusercontent.com/tmforum-apis/TMF629_CustomerManagement/main/TMF629-Customer-v4.0.0.swagger.json
curl.exe -sL -o tmf666.json https://raw.githubusercontent.com/tmforum-apis/TMF666_AccountManagement/main/TMF666-Account-v4.0.0.swagger.json
(Get-Content tmf632.json -Raw | ConvertFrom-Json).definitions.Individual.properties.PSObject.Properties.Name
(Get-Content tmf629.json -Raw | ConvertFrom-Json).definitions.Customer.properties.PSObject.Properties.Name
(Get-Content tmf666.json -Raw | ConvertFrom-Json).definitions.BillingAccount.properties.PSObject.Properties.Name

# macOS y Linux
curl -sL -o tmf632.json https://raw.githubusercontent.com/tmforum-apis/TMF632_PartyManagement/main/TMF632-Party-v4.0.0.swagger.json
curl -sL -o tmf629.json https://raw.githubusercontent.com/tmforum-apis/TMF629_CustomerManagement/main/TMF629-Customer-v4.0.0.swagger.json
curl -sL -o tmf666.json https://raw.githubusercontent.com/tmforum-apis/TMF666_AccountManagement/main/TMF666-Account-v4.0.0.swagger.json
python3 -c "import json; print(list(json.load(open('tmf632.json'))['definitions']['Individual']['properties']))"
python3 -c "import json; print(list(json.load(open('tmf629.json'))['definitions']['Customer']['properties']))"
python3 -c "import json; print(list(json.load(open('tmf666.json'))['definitions']['BillingAccount']['properties']))"
```

1. En la persona (`Individual`) busca los datos que son de la persona y de nadie más: `givenName`, `familyName`, `birthDate`, `individualIdentification` (sus documentos) y `contactMedium`.
2. En el cliente (`Customer`) busca `engagedParty`, `status`, `account`, `creditProfile` y `paymentMethod`.
3. En la cuenta (`BillingAccount`) busca `billStructure`, `defaultPaymentMethod`, `accountBalance`, `creditLimit` y `accountRelationship`. Borra los archivos al terminar.

**Qué observar:** el cliente no repite el documento ni los datos de la persona: su `name` es solo un rótulo, y el campo `engagedParty` **apunta** a la persona (o a la organización) que hace de cliente. La cuenta tampoco: guarda cómo se arma la factura (`billStructure`), con qué se paga y cuánto se debe. El campo `accountRelationship` es el que permite colgar unas cuentas de otras, que es la jerarquía de la sección siguiente. Si los nombres cambian, TM Forum pudo publicar una versión nueva; estas siguen en los mismos repositorios.

## Jerarquías: el hogar con varios servicios y la empresa con cien sucursales

Con los cuatro niveles separados, el CRM puede representar relaciones que no caben en una fila. Hay dos casos que todo operador tiene que resolver.

**El hogar con varios servicios.** Esteban Molina es cliente de Fibra Ejemplo en otra ciudad. Tiene «Hogar 500» en su casa, le paga a su madre el «Hogar 200» de la casa de ella y tiene una panadería con «Hogar 1000» e IP fija. Es una sola persona y un solo cliente (52410), pero no quiere una sola factura: la de la panadería la lleva su contador, se paga por transferencia desde la cuenta del negocio y conviene que cierre el día 1, cuando el contador hace sus cuentas. Así que Esteban tiene **dos cuentas**: `CF-52410`, «Casa», con débito automático y ciclo del 15, que paga su Internet y el de su madre, y `CF-52410-2`, «Panadería», con transferencia y ciclo del 1.

La pregunta de diseño es siempre la misma: **cada cuenta es una factura**. Un servicio cuelga de la cuenta que lo paga, y moverlo de cuenta cambia qué factura lo trae, con qué medio se paga y en qué ciclo cierra. A la red le da igual: el puerto, la ONT y la velocidad no se enteran.

**La empresa con cien sucursales.** Imagina una cadena de farmacias ficticia, Farmacias Ejemplo, con cien locales en las tres ciudades, cada uno con su enlace de fibra. Quiere tres cosas a la vez: que cada sucursal vea su consumo, que cada una de sus tres regiones controle su presupuesto y que la casa matriz pague **una sola factura** al mes. Eso no se resuelve con cien clientes, ni con una cuenta de cien líneas: se resuelve con una **jerarquía de cuentas** (*account hierarchy*).

- Arriba, el cliente: la organización Farmacias Ejemplo, con su número fiscal y sus contactos (el gerente de compras, el de tecnología, el que firma).
- Debajo, una **cuenta pagadora** (*paying account*): la de la casa matriz, la única que recibe factura y paga.
- Debajo, tres cuentas de región y, debajo de cada una, las cuentas de sus sucursales. Son **cuentas no pagadoras** (*non-paying accounts*): acumulan cargos y emiten un detalle, pero su saldo sube a la cuenta de arriba.
- En cada sucursal, sus servicios.

*Diagrama: **Dos jerarquías, la misma regla.** A la izquierda, el hogar de Esteban Molina: una persona, un cliente y dos cuentas; la cuenta «Casa» paga dos servicios (su casa y la de su madre) y la cuenta «Panadería» paga uno. A la derecha, Farmacias Ejemplo: una organización, una cuenta pagadora en la casa matriz, tres cuentas de región que no pagan y, debajo, las cuentas de las sucursales con sus enlaces (se dibujan cuatro de cien). El símbolo de factura marca qué cuentas reciben una factura para pagar; las demás solo reciben un detalle. Las flechas punteadas muestran hacia dónde sube el saldo.* ([ver el diagrama](https://aaramirez.github.io/bss/03-crm.html#03-diagrama-2))

Las jerarquías también explican muchos reclamos de empresas: una sucursal que cerró y se sigue facturando, o una región que recibe cobros de otra.

Arma una jerarquía y mueve un servicio entre cuentas. Mira qué facturas cambian y qué no.

> **Laboratorio interactivo: Arma la jerarquía**
>
> Esteban Molina tiene dos cuentas y tres servicios. Mueve cada servicio a la cuenta que lo paga o crea una tercera cuenta para que su madre pague el suyo. Mira cómo cambian las facturas de cada cuenta, su medio de pago y su ciclo, y qué no se entera de nada.
>
> Precios de ejemplo con el impuesto de ejemplo del 15 % ya incluido. Una cuenta es una factura: el servicio cuelga de la cuenta que lo paga.
>
> Se usa en la página: https://aaramirez.github.io/bss/03-crm.html#03-lab-1

## Identidad, documentos y evaluación de crédito antes de vender

Antes de venderle a alguien, el operador quiere responder tres preguntas: **¿es quien dice ser?, ¿ya lo conozco? y ¿va a pagar?** Las tres se responden en el CRM o desde el CRM, en segundos, mientras la persona espera en la web o frente al vendedor.

**¿Ya lo conozco?** Con el documento, el correo y el celular, el CRM busca si esa persona ya existe: como cliente, como excliente con deuda o como **prospecto** (*lead*), alguien que mostró interés pero no compró. Si existe, la venta se cuelga de esa ficha: es la primera defensa contra los duplicados.

**¿Es quien dice ser?** A esto la banca le dice **conocer al cliente** (*Know Your Customer*, KYC), y los operadores lo adoptaron por dos motivos: el fraude de suscripción, en el que alguien contrata con datos ajenos y desaparece con los equipos, y las reglas de algunos países que exigen identificar al titular de cada línea. Las formas de comprobarlo van de la más simple a la más fuerte: un código de un solo uso enviado al celular, la foto del documento por los dos lados, una foto de la cara comparada con la del documento (**biometría**, *biometrics*) o la consulta del documento en un registro oficial donde el país lo permite.

**¿Va a pagar?** La **evaluación de crédito** (*credit check*) mira dos fuentes. La externa es un **buró de crédito** (*credit bureau*), una empresa que reúne el historial de pagos de las personas con bancos y comercios y entrega un puntaje. La interna es la propia historia: ¿fue cliente antes?, ¿se fue debiendo?, ¿se le castigó una deuda? El resultado se guarda en el **perfil de crédito** (*credit profile*) del cliente (en la TMF629, el campo `creditProfile`, con un puntaje y un nivel de riesgo) y decide qué se le puede vender:

- **Riesgo bajo**: se aprueba lo que pidió.
- **Riesgo medio**: se aprueba con condiciones, como débito automático obligatorio, un depósito en garantía o sin equipos adicionales en comodato.
- **Riesgo alto**: se le ofrece el plan prepago, que no presta dinero (capítulo 8), o se rechaza.

*Diagrama: **Antes de vender: identidad y crédito, mensaje por mensaje.** Cinco participantes, de izquierda a derecha: la web, el CRM, el servicio de validación de identidad, el buró de crédito y la gestión de pedidos. El tiempo corre hacia abajo. En la búsqueda (① y ②), la web manda el documento, el correo y el celular de Carmen, y el CRM no encuentra a nadie: el correo del prospecto de noviembre tiene una mayúscula. En la identidad (③ y ④), el CRM pide que se le mande un código al celular y Carmen lo escribe. En el crédito (⑤ y ⑥), el CRM consulta el buró y su propia historia, y recibe «riesgo bajo». En la decisión (⑦ y ⑧), el CRM crea la clienta 48214 y la cuenta `CF-48214` y le avisa a la gestión de pedidos que puede seguir. A la derecha, cuánto tarda cada fase: todo en unos segundos.* ([ver el diagrama](https://aaramirez.github.io/bss/03-crm.html#03-diagrama-3))

Con Carmen, todo salió en verde: el código llegó a su celular, su documento no tenía deudas y el buró la puso en riesgo bajo. Sin depósito y con la tarjeta registrada para el débito automático. Lo que pasa en el pedido cuando una validación falla es tema del [capítulo 5](https://aaramirez.github.io/bss/05-el-pedido.html); el fraude de suscripción a fondo, del [capítulo 11](https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html) y del curso [Antifraude](https://aaramirez.github.io/antifraude/).

La evaluación de crédito **es una regla, no una opinión sobre la persona**, y se revisa con datos: cuántos aprobados terminaron en mora y cuántos rechazados habrían pagado.

## La vista de 360 grados: todo el cliente en una pantalla

La pantalla que usó Lucía se llama **vista 360** (*360-degree customer view*): una sola página con todo lo que importa del cliente, para no abrir seis sistemas mientras el cliente espera.

Lo importante de la vista 360 es lo que **no** es: no es una copia de todo en el CRM. La mayoría de sus datos los **lee en el momento** de su fuente de verdad, el sistema que es dueño de cada dato, como explica el capítulo 1. El plan y su precio salen del catálogo; el pedido, de la gestión de pedidos; la factura y el saldo, de la facturación; el último pago, de los pagos; el estado de la ONT, del OSS o del **NMS** (*Network Management System*, el sistema que vigila la red). Lo que sí es propio del CRM son la persona, el cliente, las cuentas, los contactos y la historia de **interacciones** (*interactions*): cada llamada, chat, visita a la tienda o correo, con su fecha, su canal, su motivo y su resultado.

*Diagrama: **La vista 360 de Carmen, y de dónde sale cada dato.** En el centro, la pantalla que ve Lucía, dividida en recuadros: la cabecera con el nombre, el número de clienta y el estado; los servicios con el plan y su precio; el último pedido; la última factura con su vencimiento; el medio de pago; el estado de la ONT; y, abajo, la línea de tiempo de interacciones. Alrededor, los sistemas que son dueños de cada recuadro, unidos con una línea: el CRM (cabecera e interacciones), el catálogo (plan y precio), la gestión de pedidos (`PC-48213`), la facturación (`FAC-0104821`), los pagos (débito automático) y el OSS con el NMS (ONT en línea). Las líneas continuas son datos guardados en el CRM; las punteadas, datos que la pantalla lee en el momento de otro sistema.* ([ver el diagrama](https://aaramirez.github.io/bss/03-crm.html#03-diagrama-4))

Con esa pantalla, la llamada de Carmen se resolvió sola. Lucía vio que el pedido `PC-48213` se completó el viernes 5 a las 11:05, que su ciclo corta el día 8 y que el jueves 4 Carmen ya había llamado para confirmar la visita del técnico. La primera factura, `FAC-0104821`, trae los días del 5 al 7 de diciembre, que Carmen ya tuvo el servicio, y el mes que empieza el 8, porque los cargos fijos se cobran por adelantado; las dos partes con el precio de promoción: US$3,90 por los tres días y US$39 por el mes. La instalación aparece cobrada y bonificada, y el impuesto de ejemplo ya viene incluido: US$42,90. Cómo se calcula cada línea es tema del [capítulo 7](https://aaramirez.github.io/bss/07-facturacion.html); lo que importa aquí es que Lucía no tuvo que preguntarle nada a nadie.

Al cerrar, Lucía registró la interacción: canal telefónico, motivo «consulta de primera factura», resultado «explicada, sin ajuste». Sumados, esos registros le dicen al operador cuántas personas llaman por la primera factura.

Tres reglas hacen que una vista 360 sirva y no estorbe:

- **Lo urgente arriba.** Un servicio suspendido, una falla abierta en su zona o un reclamo sin cerrar se ven antes que la dirección.
- **Cada dato con su hora.** «ONT en línea» no dice nada si no dice desde cuándo; una deuda «al día» puede tener un pago de ayer que todavía no se concilió (capítulo 9).
- **Permisos por rol.** Un agente ve el documento enmascarado y no puede borrar una deuda; un supervisor puede aplicar un ajuste con un motivo. Lo que cada rol ve y hace se configura, no se deja a la buena voluntad.

## Prospectos, embudo de ventas y campañas

La ficha de Carmen no empezó el 3 de diciembre. Empezó a mediados de noviembre, cuando Fibra Ejemplo anunció la fibra en Las Acacias y ella dejó su correo en la web: «Avísame cuando pueda contratar». En ese momento Carmen no era clienta: era un **prospecto** (*lead*).

El CRM sigue a los prospectos por un **embudo de ventas** (*sales funnel*): las etapas que separan a una persona interesada de una que compró, con cuántas personas quedan en cada una. En una venta residencial por la web, el embudo de la promoción de diciembre en una ciudad podría verse así, con números de ejemplo:

*Diagrama: **El embudo de la promoción web de diciembre (números de ejemplo).** Cinco barras horizontales, cada una más corta que la anterior: 20.000 visitas a la página de la promoción, 4.000 personas que consultan la cobertura de su dirección, 2.800 con cobertura, 1.100 que empiezan el pedido y 640 que lo completan. A la derecha de cada barra, el porcentaje que pasa a la siguiente etapa. Debajo, en otro color, lo que el operador aprende de cada salto: las 1.200 direcciones sin cobertura van a planificación de la red, y los 460 pedidos abandonados reciben un recordatorio si dieron permiso.* ([ver el diagrama](https://aaramirez.github.io/bss/03-crm.html#03-diagrama-5))

Cada salto del embudo tiene un dueño y una pregunta: ¿por qué casi la mitad de los que empiezan el pedido no lo terminan? Y los que no tienen cobertura son información para la red: una calle con cien prospectos sin fibra es un argumento para llevarla.

En las ventas a empresas, el prospecto que se califica (tiene presupuesto, necesidad y quién decide) se vuelve una **oportunidad** (*opportunity*): una venta posible, con un monto estimado, una probabilidad y una fecha de cierre, que un ejecutivo trabaja durante semanas. TM Forum describe prospectos y oportunidades en su API de ventas, la TMF699.

Las **campañas** (*campaigns*) son la otra cara: el operador elige un grupo de personas, un **segmento** (*segment*), y les manda una oferta por un canal. «Clientes de Hogar 200 con más de un año y sin deuda: suba a Hogar 500 por US$5 más durante seis meses». El CRM aporta el segmento, el catálogo aporta la oferta y el CRM registra quién respondió. Una campaña bien hecha excluye a quien ya tiene la oferta, a quien está en mora y a quien no dio permiso para recibir publicidad por ese canal, que es el tema de la sección siguiente.

## Consentimientos y protección de datos personales

La ficha del cliente está llena de **datos personales** (*personal data*): nombre, documento, dirección, teléfono, correo, hábitos de pago. Casi todos los países de la región tienen una ley que dice qué puede hacer una empresa con ellos. Las reglas cambian de un país a otro (Brasil tiene la Ley 13.709 de 2018, la Ley General de Protección de Datos, o LGPD por su nombre en portugués; Colombia, la Ley 1581 de 2012; la Unión Europea, su Reglamento General de Protección de Datos, el RGPD), pero en términos generales dicen lo mismo:

- Se recogen los datos que hacen falta para una **finalidad** (*purpose*) concreta, no todos los que se puedan.
- Lo necesario para cumplir el contrato (instalar, facturar, avisar de una falla o de una factura vencida) se apoya en el propio contrato. Lo demás, como la publicidad o compartir los datos con otra empresa, necesita un **consentimiento** (*consent*) específico, que se puede retirar en cualquier momento.
- La persona puede pedir ver sus datos, corregirlos, oponerse a ciertos usos y, cuando ya no hay una obligación que obligue a guardarlos, pedir que se borren. En varios países de la región a esto se le dice derechos ARCO (acceso, rectificación, cancelación y oposición).
- Los datos se protegen: cada empleado ve solo lo que necesita y queda registrado quién miró o cambió qué.

En el CRM eso se traduce en campos concretos. Cada consentimiento se guarda **por finalidad y por canal**, con la fecha, el canal por donde se dio y el texto que la persona aceptó. Cuando Carmen contrató, aceptó el contrato y la factura electrónica y dijo que sí a los avisos de servicio y de cobranza por SMS y WhatsApp. Antes, como prospecto, había aceptado recibir ofertas por correo, y en la llamada del 20 de noviembre pidió que no la llamaran con publicidad. Las tres decisiones quedaron registradas, cada una con su fecha.

Dos consecuencias prácticas: **una campaña lee los permisos antes de salir**, no después, y **la baja no borra todo**: las facturas se guardan los años que pida la ley tributaria, y se borra o se anonimiza lo que ya no tiene una razón legal para quedarse.

TM Forum tiene una API para esto, la TMF644, de gestión de privacidad, que guarda las preferencias de cada parte y las consulta antes de usar sus datos. Los datos de tarjeta, que tienen sus propias reglas, no se guardan en el CRM: los custodia la pasarela, como cuenta el curso [Pasarelas de pago](https://aaramirez.github.io/pasarelas-de-pago/).

## Clientes duplicados y calidad del dato: el costo de no cuidarla

Volvamos al buscador de Lucía, que mostró dos Cármenes. El registro sin tilde era el prospecto de noviembre: cuando Carmen compró por la web, el sistema debía reconocerla por el correo y convertir ese prospecto en clienta, pero alguien había escrito el correo con una mayúscula y la búsqueda no coincidió. Quedaron dos fichas. Y había una tercera que Lucía no vio, porque el nombre no coincidía: el 20 de noviembre Carmen había llamado para preguntar si había cobertura en su casa, y el agente de turno creó un contacto nuevo con su celular y su nombre escrito «Carmen Díaz R.», en vez de buscarla primero.

Un **duplicado** (*duplicate record*) cuesta dinero de maneras muy concretas:

- **Pagos que caen en la ficha equivocada.** Un pago aplicado al duplicado deja la cuenta real con deuda; la cobranza suspende a quien pagó (capítulos 9 y 10).
- **Crédito mal evaluado.** Alguien que se fue debiendo vuelve con el nombre escrito distinto y el CRM no lo reconoce: se le aprueba un equipo que no va a pagar.
- **Permisos que se pierden.** El «no me llamen» quedó en una ficha y la campaña usa otra.
- **Campañas mal dirigidas.** Se le ofrece «hazte cliente» a quien ya es cliente, o dos veces la misma oferta.
- **Historia partida.** El agente no ve la llamada anterior y el cliente tiene que contar todo de nuevo.
- **Números falsos.** El reporte dice que hay más clientes de los que hay, y las decisiones se toman con esa cifra.

La solución tiene dos tiempos. **Prevenir** en la entrada: buscar antes de crear, validar el documento con su dígito verificador, escribir los correos en minúsculas, guardar los teléfonos con un solo formato y elegir la dirección de una lista normalizada, no escribirla a mano. Y **corregir** lo que ya entró, con un proceso de **deduplicación** (*deduplication*) que tiene tres pasos:

1. **Encontrar candidatos.** Se comparan las fichas por claves: el mismo documento es casi seguro la misma persona; el mismo correo o el mismo celular, muy probable; un nombre parecido en la misma dirección, posible. A comparar con tolerancia («Diaz» y «Díaz», «Carmen Díaz R.» y «Carmen Díaz») se le dice **coincidencia aproximada** (*fuzzy matching*).
2. **Decidir cuál sobrevive.** Se elige un **registro maestro** (*master record*) y, campo por campo, qué valor queda. A esas decisiones se les dice **reglas de supervivencia** (*survivorship rules*): el documento validado gana al no validado, el dato más reciente gana al más viejo y, en los permisos, gana el más restrictivo.
3. **Fusionar sin perder historia.** Las interacciones, pedidos, facturas y permisos de las fichas que desaparecen se mueven al registro maestro, y cada ficha absorbida queda marcada como «fusionada en 48214», para que cualquier sistema que la tenga guardada sepa a dónde mirar.

Al resultado se le dice **registro dorado** (*golden record*): la ficha única y confiable de esa persona. Fusiona las tres fichas de Carmen y mira qué se conserva según las reglas que elijas.

> **Laboratorio interactivo: Fichas duplicadas**
>
> Hay tres fichas de Carmen: el prospecto de noviembre, el contacto de la llamada del 20 de noviembre y la clienta 48214. Mira qué las une, elige cuál sobrevive, qué historia conservas y qué regla aplicas a los permisos, y fusiona. Mira qué historia queda, qué se pierde y si algún permiso de Carmen quedó en riesgo.
>
> Cambia una opción y vuelve a fusionar. La combinación buena conserva toda la historia, el número de clienta y cada permiso con su fecha.
>
> Se usa en la página: https://aaramirez.github.io/bss/03-crm.html#03-lab-2

### Práctica (en el navegador): Encuentra los duplicados en una hoja de cálculo

Vas a hacer el primer paso de una deduplicación con datos inventados. Abre una hoja de cálculo en blanco (Google Sheets, Excel en la web o LibreOffice Calc) y copia esta tabla desde la celda A1:

| Ficha | Nombre | Correo | Celular |
|---|---|---|---|
| F1 | Carmen Diaz | Carmen.Diaz@ejemplo.com |  |
| F2 | Carmen Díaz R. |  | (09) 555-0199 |
| F3 | Carmen Díaz | carmen.diaz@ejemplo.com | 09 555 0199 |
| F4 | Marcos Ibáñez | marcos.ibanez@ejemplo.com | (09) 555-0137 |
| F5 | Marcos Ibañez |  | 09-555-0137 |
| F6 | Elena Paredes | elena.paredes@ejemplo.com | (09) 555-0114 |

1. En E2 normaliza el correo: `=MINUSC(ESPACIOS(C2))` (en una hoja en inglés, `=LOWER(TRIM(C2))`). Cópiala hasta E7.
2. En F2 deja solo los dígitos del celular: `=SUSTITUIR(SUSTITUIR(SUSTITUIR(SUSTITUIR(D2;"(";"");")";"");"-";"");" ";"")` (en inglés, `=SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(D2,"(",""),")",""),"-","")," ","")`). Cópiala hasta F7.
3. En G2 cuenta cuántas fichas comparten ese correo o ese celular: `=SI(E2="";0;CONTAR.SI(E$2:E$7;E2)-1)+SI(F2="";0;CONTAR.SI(F$2:F$7;F2)-1)` (en inglés, `=IF(E2="",0,COUNTIF(E$2:E$7,E2)-1)+IF(F2="",0,COUNTIF(F$2:F$7,F2)-1)`). Cópiala hasta G7.
4. Compara el resultado con lo que habrías encontrado buscando el nombre tal como está escrito.

**Qué observar:** buscando el nombre exacto no aparece ningún duplicado, porque las seis fichas se escriben distinto. Con el correo y el celular normalizados, F1 y F3 coinciden por el correo, F2 y F3 por el celular, y F4 y F5 por el celular: tres pares, dos personas repetidas. F1 y F2 no tienen nada en común, y solo se unen a través de F3; por eso un buen proceso compara todas contra todas. Elena (F6) no tiene pareja. Si tu hoja usa coma como separador de argumentos en lugar de punto y coma, cambia los `;` por `,`.

> **Un caso real.** Un operador FTTH de la región empezó a recibir reclamos de clientes suspendidos que juraban haber pagado. Tenían razón: sus pagos en agentes llegaban con el número de documento, y el sistema los aplicaba a la primera ficha que encontraba con ese documento, que a veces era un duplicado viejo sin servicios. El dinero entraba, la deuda real seguía abierta y la cobranza suspendía. La corrección no fue cambiar la cobranza: fue limpiar el CRM. Se cruzaron todas las fichas por documento, correo y teléfono, se fusionaron miles de duplicados con reglas escritas y revisadas por atención y por finanzas, y se agregó una regla en la entrada: nadie crea una ficha sin buscar antes. Los reclamos por «pagué y me cortaron» bajaron a una fracción en dos ciclos.

## Lo que este curso no desarrolla del CRM

Varios temas del CRM tienen su propio curso en esta biblioteca:

- **El CRM a fondo**: los canales digitales, la automatización de campañas, la analítica y la inteligencia del cliente, en [Sistemas CRM](https://aaramirez.github.io/sistemas-crm/temario.html).
- **La atención**: cómo llegan las llamadas, los chats y los mensajes, cómo se reparten entre los agentes y cómo se mide la atención, en [Cómo funciona un call center](https://aaramirez.github.io/call-center/temario.html).
- **El ticket técnico**: cuando el reclamo es de la red, el caso se sigue en el curso [NMS](https://aaramirez.github.io/nms/temario.html).

En el mercado hay CRM genéricos que se adaptan a un operador, como Salesforce, Microsoft Dynamics 365 o los de código abierto SuiteCRM y Odoo, y suites de la industria con el CRM integrado al catálogo y la facturación. Son solo ejemplos públicos: los cuatro niveles de la ficha, la vista 360 y los permisos existen en todos con otros nombres.

> **En la práctica.** Si atiendes clientes, busca siempre antes de crear: por documento, por celular y por correo. Si encuentras dos fichas de la misma persona, no elijas una y sigas: repórtalas para fusionarlas, porque la próxima vez un pago puede caer en la equivocada. Si vendes, separa desde el principio quién es el cliente, quién paga y dónde se instala: un hijo que paga el Internet de su madre es una cuenta, no un cliente inventado. Y si trabajas en mercadeo, pide el segmento con los permisos ya aplicados; una campaña que llama a quien dijo «no me llamen» cuesta más que la venta que consigue.

La idea con la que cierra este capítulo es la que ordena toda la ficha: **separar persona, cuenta y servicio es lo que permite facturar bien a un hogar y a una empresa con el mismo sistema.**

### Pruébate

- **¿Qué diferencia hay entre el cliente y la cuenta de facturación?**
  Respuesta: El cliente es la relación de una persona u organización con el operador, con su estado y su historia; la cuenta es a quién y cómo se le cobra: ciclo, medio de pago, dónde llega la factura y saldo. Un cliente puede tener varias cuentas, y cada cuenta es una factura.
- **Carmen se muda a Los Pinos con su mismo número. ¿Qué nivel de su ficha cambia?**
  Respuesta: El servicio, porque cambia la dirección de instalación. La persona, la clienta 48214, la cuenta `CF-48214` y su historia quedan iguales.
- **Una empresa quiere una sola factura para cien sucursales, pero que cada región vea su gasto. ¿Cómo se representa?**
  Respuesta: Con una jerarquía de cuentas: una cuenta pagadora en la casa matriz, cuentas de región y de sucursal que no pagan y suben su saldo a la de arriba, y los servicios colgados de cada sucursal.
- **¿Por qué la vista 360 no debería copiar todos los datos en el CRM?**
  Respuesta: Porque cada dato tiene un sistema dueño. Si la vista copia el precio, el saldo o el estado de la ONT, tarde o temprano muestra una copia vieja; si los lee en el momento de su fuente de verdad, muestra lo que es.
- **Carmen dijo «sí» a ofertas por correo como prospecto y «no» a llamadas de publicidad en la llamada del 20 de noviembre. Al fusionar sus fichas, ¿qué regla se aplica a los permisos?**
  Respuesta: La más restrictiva por canal, con su fecha: se conserva el «no» a las llamadas y el «sí» al correo, porque cada permiso es de una finalidad y un canal distintos.
- **Nombra tres costos de tener clientes duplicados.**
  Respuesta: Pagos aplicados a la ficha equivocada (y suspensiones injustas), créditos aprobados a quien ya debía, permisos perdidos, campañas mal dirigidas, historia partida y reportes con más clientes de los que hay.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el dígito verificador de un documento de identidad y cómo detecta un error de tipeo?
   Pista: busca «dígito verificador módulo 11».
2. ¿Qué datos reúne un buró de crédito en tu país, quién lo regula y qué derecho tienes a ver tu propio reporte?
3. ¿Qué es la distancia de Levenshtein y por qué sirve para decidir si dos nombres escritos distinto son el mismo?
   Pista: busca «distancia de edición entre cadenas».
4. ¿Qué es la anonimización de datos y en qué se diferencia de la seudonimización?
   Pista: búscalo junto con el nombre de la ley de protección de datos de tu país.
5. ¿Qué es un sistema de gestión de datos maestros (MDM) y cuándo una empresa lo pone al lado de su CRM?
   Pista: busca «Master Data Management golden record».

### Para saber más

- [BSS: del producto a la factura, capítulo 34 de Cómo funciona un telco](https://aaramirez.github.io/telco/34-bss.html) · lectura
- [TMF629 Customer Management API, especificación pública de TM Forum (inglés)](https://github.com/tmforum-apis/TMF629_CustomerManagement) · norma
- [TMF666 Account Management API, especificación pública de TM Forum (inglés)](https://github.com/tmforum-apis/TMF666_AccountManagement) · norma
- [Gestión de relaciones con clientes (Wikipedia)](https://es.wikipedia.org/wiki/Customer_relationship_management) · lectura
- [Deduplicación de registros, record linkage (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Record_linkage) · lectura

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

---

# Mediación y tarificación: contar lo que se usó y ponerle precio

*Cada llamada que hace Carmen deja un registro en la red. Antes de llegar a su factura, ese registro viaja en un archivo, pasa por una aduana que lo limpia, lo pone en un formato común y lo asigna a su cuenta, y recién entonces recibe un precio. Este capítulo sigue ese viaje y muestra dónde se pierde o se duplica el dinero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/06-mediacion-y-tarificacion.html.

El 12 de diciembre a las 10:12, Carmen Díaz levanta el teléfono fijo de su casa, la 214 de Las Acacias, y llama al celular de su hermana. Hablan 4 minutos y 25 segundos. Cuando cuelga, la central de voz de Fibra Ejemplo ya escribió una línea que dice, en su idioma, quién llamó, a quién, cuándo y cuánto duró. Esa línea va a recorrer un camino largo: viajará en un archivo junto a miles de otras, la revisará un sistema que desconfía de todo, le pondrá el nombre de Carmen y el número de su cuenta, y otro sistema le pondrá precio: US$0,25. Recién entonces esperará al cierre del ciclo para entrar en una factura.

Esos dos sistemas son la **mediación** (*mediation*), que recoge y limpia los registros de uso, y la **tarificación** (*rating*), que les pone precio. Nadie los ve, y casi nadie se acuerda de ellos hasta que un cliente reclama que le cobraron dos veces la misma llamada o hasta que alguien descubre que un mes entero de llamadas nunca llegó a la factura. Este capítulo los abre.

> **Imagínalo así.** Piensa en la empresa de agua de una ciudad. Cada casa tiene un medidor, pero los medidores son de varias marcas y cada una muestra la lectura a su manera. Un lector recorre las calles y anota los números; en la oficina, alguien revisa las planillas: descarta la lectura imposible («esta casa gastó más que un estadio»), la que está repetida porque el lector pasó dos veces, y la del medidor que no figura en ningún contrato. Después pasa todo a un formato único y le pone a cada lectura el nombre del dueño de la casa. Recién ahí el área de tarifas aplica el precio: tanto por metro cúbico, más caro si se pasó del consumo básico. Si una planilla se pierde en el camino, esa casa usó agua gratis; si se carga dos veces, paga doble.

En la analogía, el medidor es la red; la oficina que revisa es la mediación; el área de tarifas es la tarificación, y la cuenta del agua es la factura del capítulo 7.

## El registro de uso: llamadas, sesiones y consumo de datos

Todo empieza con un **registro de uso** (*usage record*): una anotación que deja un equipo de la red cada vez que alguien usa un servicio que podría cobrarse.

El más antiguo y conocido es el **CDR** (*Call Detail Record*, registro de detalle de llamada), que escribe la central de voz por cada llamada. En Fibra Ejemplo, la voz viaja como voz sobre **IP** (*Internet Protocol*, el protocolo de Internet) con el protocolo **SIP** (*Session Initiation Protocol*, protocolo de inicio de sesión), y el núcleo de voz anota la llamada cuando ve la respuesta del otro lado y la cierra cuando alguien cuelga. El capítulo 22 de «Cómo funciona un telco», [«Voz sobre IP»](https://aaramirez.github.io/telco/22-voz-sobre-ip.html), cuenta ese recorrido. Así se ve, simplificado, el CDR de la llamada de Carmen tal como lo escribe la central, en el formato propio de su fabricante:

```
CDR|NV-NORTE-1|0000918274|20251212101203|20251212101628|025550148|095550172|265|16|TRK-MOV-2
```

Diez campos separados por barras: el tipo de registro, la central que lo escribió, un número de secuencia, la hora de inicio y la de fin, el número que llama, el número llamado, la duración en segundos, el motivo del fin de la llamada (16 es «colgó normalmente» en la numeración de causas que usa la telefonía) y la **troncal** (*trunk*) por la que salió la llamada hacia el operador móvil. Otro fabricante escribiría lo mismo en otro orden, con otros nombres o en un formato binario; los de la telefonía móvil siguen la norma TS 32.298 del **3GPP** (*3rd Generation Partnership Project*, el grupo que escribe las normas de la telefonía móvil), que codifica los CDR en **ASN.1** (*Abstract Syntax Notation One*, notación de sintaxis abstracta uno).

Como no todo uso es una llamada, la industria habla de **xDR** (cualquier «registro de detalle»), una familia que incluye los registros de sesiones de datos, de mensajes, de eventos (alquilar una película, comprar una recarga) y de tráfico. En la banda ancha fija, el registro de uso de Internet es la **contabilidad de RADIUS** (*RADIUS accounting*): el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que atiende las sesiones de los clientes, le avisa al servidor **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios) cuándo empieza cada sesión, cuánto lleva consumido cada quince minutos y cuándo termina, con los bytes de subida y de bajada. Cómo se leen esos registros, con sus trampas (los contadores son acumulados y dan la vuelta), lo explica el curso [BNG](https://aaramirez.github.io/bng/05-radius.html); el protocolo a fondo está en [RADIUS y AAA](https://aaramirez.github.io/radius-y-aaa/temario.html).

Los registros no viajan uno por uno. La central de voz los junta en **archivos** que cierra cada cierto tiempo (en Fibra Ejemplo, cada quince minutos o cada diez mil registros, lo que pase primero), los numera en orden y los deja en una carpeta de donde la mediación los recoge por **SFTP** (*SSH File Transfer Protocol*, protocolo seguro de transferencia de archivos). El número del archivo importa tanto como su contenido: si después del 4127 llega el 4129, falta uno.

*Diagrama: **De la red a la factura.** Tres franjas, de abajo hacia arriba. Abajo, en azul, la red: el núcleo de voz con sus archivos de CDR, el BNG con la contabilidad de RADIUS y los routers de los enlaces de empresa con sus contadores de tráfico. En el medio, en color tierra, la mediación, con sus etapas en fila: recolectar, validar, normalizar, quitar duplicados, enriquecer y distribuir; debajo, la cuarentena, adonde van los registros que no pasan. Arriba, quienes reciben los registros limpios: la tarificación, que los manda valorados a la facturación; el aseguramiento de ingresos y el control de fraude, que miran los mismos registros con otros ojos; y la liquidación con otros operadores. A un costado, separado, el cobro en línea, que habla con la red mientras la llamada ocurre.* ([ver el diagrama](https://aaramirez.github.io/bss/06-mediacion-y-tarificacion.html#06-diagrama-1))

## Mediación: recolectar, validar, normalizar, quitar duplicados y enriquecer

La mediación es una cadena de etapas. Cada una deja pasar lo que sirve y aparta lo que no, y ninguna borra nada: lo que se aparta queda guardado con el motivo, porque un registro descartado por error es dinero perdido.

**Recolectar** (*collect*). La mediación va a buscar los archivos de cada equipo, comprueba que la secuencia esté completa y que el archivo no esté cortado, y cuenta cuántos registros trae. Ese número es el **total de control** (*control total*): si la central dice que escribió 9.812 registros y a la mediación llegaron 9.811, hay que encontrar el que falta.

**Validar** (*validate*). Cada registro se revisa por dentro: que tenga todos los campos obligatorios, que la duración no sea negativa, que la fecha no esté en el futuro ni sea de hace seis meses, que los números tengan la forma de un número. Un registro que no pasa es **corrupto** y va a la **cuarentena** (*suspense*), una zona aparte donde una persona o una regla decide qué hacer con él.

**Normalizar** (*normalize*). Cada fabricante escribe a su manera; la mediación lo traduce todo a un **formato común**. Las fechas pasan a una misma zona horaria, las duraciones a segundos, los números al formato completo con su código de área, y los nombres de los campos a los mismos en todos los registros. Después de esta etapa, una llamada del núcleo de voz de la central Norte y una de la central Sur se ven iguales.

**Quitar duplicados** (*deduplicate*). Un archivo que se recogió dos veces, dos equipos redundantes que anotaron la misma llamada, un reenvío después de una falla: los duplicados llegan por muchos caminos. La mediación busca registros con la misma **clave** (*key*): el identificador del equipo y su número de secuencia, o la combinación de origen, destino, hora de inicio y duración. El que repite una clave ya vista se aparta.

**Enriquecer** (*enrich*). El registro de la red no sabe quién es Carmen; solo sabe que llamó el `025550148`. La mediación consulta los productos activos del **BSS** (*Business Support Systems*, los sistemas del negocio) y le agrega al registro el cliente (`48214`), la cuenta (`CF-48214`), el plan, el ciclo de facturación (el del día 8) y, del destino, la **clase de llamada**: local, a celular, de larga distancia nacional o internacional. Un registro cuya línea no aparece en ningún producto activo no se puede asignar: es un **huérfano** y también va a la cuarentena. Puede ser una línea de prueba, un alta que todavía no se cerró en el BSS o una baja que la red nunca apagó.

**Filtrar, juntar y distribuir.** Las llamadas no contestadas (duración cero) no se cobran y se filtran. Las llamadas muy largas, que algunas centrales parten en varios registros parciales, se juntan en uno. Y el resultado se reparte: a la tarificación, pero también al aseguramiento de ingresos (capítulo 11), al control de fraude, a la liquidación con los otros operadores por las llamadas que terminaron en sus redes y al almacén de datos de la empresa.

*Diagrama: **El viaje de una llamada de Carmen.** Seis participantes, de izquierda a derecha: el teléfono de Carmen, el núcleo de voz, la mediación, el BSS (catálogo y productos), la tarificación y la facturación. El tiempo corre hacia abajo. En la llamada (① y ②), Carmen marca y cuelga a los 4 minutos 25 segundos, y el núcleo escribe el CDR. En el transporte (③), a los quince minutos el núcleo cierra el archivo y la mediación lo recoge. En la mediación (④ a ⑥), el registro se valida y normaliza, se comprueba que no esté repetido, y la mediación le pregunta al BSS de quién es la línea y recibe el cliente, la cuenta y el ciclo. En el precio (⑦ y ⑧), la tarificación lo valora en US$0,25 y lo guarda para el ciclo. En la factura (⑨), el 8 de enero el ciclo lo incluye. A la derecha, el estado del registro en cada momento, con los nombres de la TMF635: recibido, asignado (guided), tarificado (rated) y facturado (billed).* ([ver el diagrama](https://aaramirez.github.io/bss/06-mediacion-y-tarificacion.html#06-diagrama-2))

TM Forum, la asociación de la industria que el capítulo 2 presentó, ordena este recorrido en la **TMF635** (*Usage Management*, gestión del uso), la **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) con que otros sistemas consultan los registros de uso. Su versión 4 le da a cada registro uno de estos estados: `received` (recibido), `rejected` (rechazado), `recycled` (en reproceso, después de la cuarentena), `guided` (asignado a un cliente y una cuenta), `rated` (tarificado), `rerated` (tarificado de nuevo, por ejemplo porque una tarifa estaba mal) y `billed` (ya incluido en una factura). Así se ve, resumida, la llamada de Carmen cuando sale de la tarificación:

```
{
  "id": "USO-NV-NORTE-1-0000918274",
  "usageDate": "2025-12-12T10:12:03-04:00",
  "usageType": "voz",
  "status": "rated",
  "relatedParty": [ { "id": "48214", "role": "customer" } ],
  "usageCharacteristic": [
    { "name": "origen", "value": "025550148" },
    { "name": "destino", "value": "095550172" },
    { "name": "clase", "value": "celular" },
    { "name": "segundos", "value": 265 }
  ],
  "ratedProductUsage": [ {
    "ratingDate": "2025-12-13T00:20:00-04:00",
    "usageRatingTag": "usage",
    "taxIncludedRatingAmount": { "unit": "USD", "value": 0.25 }
  } ]
}
```

Fíjate en el `id`: está armado con la central y su número de secuencia, la misma clave que usa la etapa de duplicados. Un registro que llega dos veces produce el mismo `id`, y la segunda vez se reconoce.

Ahora pasa tú un lote por la planta, y desordénalo.

> **Laboratorio interactivo: Planta de mediación**
>
> Un lote de diez registros de la línea de Carmen y de sus vecinos espera en la entrada. Mete un registro duplicado, uno corrupto, uno de una línea sin cliente o uno de una llamada sin contestar, y aprieta «Procesar el lote». Mira por qué etapa pasa cada registro, cuáles salen hacia la tarificación y cuáles quedan en la cuarentena, con su motivo. Después apaga una etapa y mira qué se cuela.
>
> Tarifas de Fibra Ejemplo, por minuto iniciado y con el impuesto incluido: celulares US$0,05, larga distancia nacional US$0,03, fijos locales incluidos. Los vecinos y sus líneas son de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/bss/06-mediacion-y-tarificacion.html#06-lab-1

## Tarificación: tarifas, franjas horarias, bolsas y excedentes

Con el registro limpio y asignado, la **tarificación** le pone precio. Para eso necesita saber cuatro cosas, y todas vienen del catálogo del capítulo 4 o del producto de Carmen: qué clase de llamada es, cuánto cuesta esa clase en su plan, en qué unidad se mide y si tiene algo incluido que se descuente primero.

**La clase de llamada** sale del número de destino. El sistema tiene una tabla de **prefijos** (*prefixes*) y busca el más largo que coincide con el número: `09` es celular; `02`, local en la ciudad Norte; otro código de área, larga distancia nacional; `00`, internacional, y dentro de los internacionales, cada país y a veces cada red tiene su propio prefijo y su propio precio. Buscar el prefijo más largo y no el primero que coincide importa: un destino internacional caro puede compartir los primeros dígitos con uno barato.

**La tarifa** es el precio por unidad de cada clase. En Fibra Ejemplo, con « + Voz»:

| Clase de llamada | Precio, impuesto incluido |
|---|---|
| A fijos locales | incluidas en el plan |
| A celulares | US$0,05 por minuto |
| Larga distancia nacional | US$0,03 por minuto |
| Internacionales | según el destino |

**La unidad de tasación** (*rating unit*) dice cómo se cuenta el tiempo. Fibra Ejemplo cobra por **minuto iniciado**: un minuto y un segundo son dos minutos. La llamada de Carmen de 265 segundos son 5 minutos, y 5 × US$0,05 = US$0,25. Otros operadores cobran por segundo, por bloques de 30 segundos o con un primer minuto entero y después por segundo. La regla parece un detalle y no lo es: aplicada a millones de llamadas, mueve una parte visible del ingreso por voz, y por eso en muchos países el regulador obliga a publicarla.

**Las franjas horarias** (*time bands*) cambian el precio según la hora o el día: más caro en horario hábil, más barato de noche o el domingo. Fibra Ejemplo no las usa en sus planes de hogar, pero muchos operadores sí, sobre todo en la larga distancia y en los planes de empresa. Para tarificar con franjas, la hora de la llamada tiene que estar bien normalizada: una central con el reloj atrasado una hora mueve llamadas de una franja a otra.

**Las bolsas** (*allowances*, *bundles*) son cantidades incluidas en el plan: «100 minutos a celulares al mes». La tarificación lleva un **contador** por cliente y por ciclo, y cada llamada consume primero de la bolsa. Lo que pasa de la bolsa es **excedente** (*overage*) y se cobra a la tarifa normal o a una especial. Con una bolsa, el orden en que se tarifican las llamadas importa: si una llamada del día 3 llega tarde, después de las del día 20, y la bolsa ya se agotó, se cobra como excedente aunque cuando ocurrió todavía había minutos incluidos.

El resultado de la tarificación es un **cargo por uso** (*usage charge*) con el impuesto incluido, como todos los precios de Fibra Ejemplo, guardado en la cuenta y esperando el cierre del ciclo. Qué parte de él es impuesto lo desglosa la facturación, como explica el capítulo 7. Como Fibra Ejemplo cobra la voz por **mes vencido**, las llamadas de Carmen del 8 de diciembre al 7 de enero llegan a la factura del 8 de enero.

Cuando una tarifa estaba mal cargada, los registros ya valorados se vuelven a tarificar con la tarifa correcta, y pasan al estado `rerated`. Por eso la tarificación guarda siempre el registro de origen junto al importe: sin el origen, no hay forma de corregir.

> **Laboratorio interactivo: Tarificador**
>
> Ocho llamadas de la línea de Carmen esperan precio. Cambia la tarifa a celulares, la unidad de tasación (minuto iniciado, bloques de 30 segundos o por segundo), agrega una franja nocturna con descuento y una bolsa de minutos incluidos. Mira el cargo de cada llamada, de dónde sale y cuánto suma el lote frente a la regla de Fibra Ejemplo.
>
> Son las llamadas a celulares y de larga distancia de Carmen en su primer período, del 8 de diciembre al 7 de enero (22 y 15 minutos), más una de sus llamadas locales. La regla de Fibra Ejemplo: minuto iniciado, US$0,05 a celulares, US$0,03 de larga distancia nacional, fijos locales incluidos, sin franjas ni bolsa. Precios con el impuesto incluido.
>
> Se usa en la página: https://aaramirez.github.io/bss/06-mediacion-y-tarificacion.html#06-lab-2

### Práctica (en la terminal): Media y tarifica un lote de llamadas con Python

Vas a hacer, en pequeño, lo que hace una planta de mediación: un programa de Python que lee ocho registros de la línea de Carmen, aparta los corruptos, los duplicados, las llamadas sin contestar y las líneas sin cliente, y tarifica el resto por minuto iniciado. Los datos están dentro del programa: no lee ni manda nada por la red. Copia el programa en un archivo llamado `mediar.py`, en una carpeta cualquiera.

```
import csv, io, math

LOTE = """id,origen,destino,inicio,segundos
A-1001,025550148,095550172,2025-12-12 10:12:03,265
A-1002,025550148,025550101,2025-12-12 10:31:40,180
A-1003,025550148,045550190,2025-12-12 12:05:10,412
A-1001,025550148,095550172,2025-12-12 10:12:03,265
A-1004,025550148,095550172,2025-12-12 15:20:00,0
A-1005,025550148,,2025-12-12 18:44:21,-30
A-1006,025550999,095550172,2025-12-12 20:02:09,95
A-1007,025550148,095550188,2025-12-12 21:15:30,61
"""
CLIENTES = {"025550148": "48214 / CF-48214"}
TARIFAS = {"local": 0.00, "celular": 0.05, "nacional": 0.03}

def clase(destino):
    if destino.startswith("09"): return "celular"
    if destino.startswith("02"): return "local"
    return "nacional"

vistos, total = set(), 0.0
for r in csv.DictReader(io.StringIO(LOTE)):
    seg = int(r["segundos"])
    if not r["destino"] or seg < 0:
        print(r["id"], "rechazado: registro corrupto"); continue
    if r["id"] in vistos:
        print(r["id"], "descartado: duplicado"); continue
    vistos.add(r["id"])
    if seg == 0:
        print(r["id"], "filtrado: llamada no contestada"); continue
    if r["origen"] not in CLIENTES:
        print(r["id"], "cuarentena: linea sin cliente"); continue
    c = clase(r["destino"])
    minutos = math.ceil(seg / 60)
    importe = minutos * TARIFAS[c]
    total += importe
    print(r["id"], CLIENTES[r["origen"]], c, minutos, "min", f"US${importe:.2f}")
print(f"Total tarificado: US${total:.2f}")
```

Después ejecútalo desde esa carpeta:

```
# Windows
python mediar.py

# macOS y Linux
python3 mediar.py
```

1. Lee la salida: cuatro registros se tarifican y cuatro se apartan, cada uno con su motivo. Anota el total.
2. Borra la línea que empieza con `if r["id"] in vistos:` y la siguiente, vuelve a ejecutar y compara el total.
3. Restaura el archivo y cambia `math.ceil(seg / 60)` por `seg / 60` (cobro por segundo). Ejecuta otra vez.

**Qué observar:** con la mediación completa, el lote suma US$0,56: la llamada a celular de 265 segundos son 5 minutos (US$0,25), la de larga distancia de 412 segundos son 7 minutos (US$0,21) y la de 61 segundos son 2 minutos (US$0,10); la local va incluida. Sin la etapa de duplicados, la primera llamada se cobra dos veces y el total sube a US$0,81: un reclamo seguro. Cobrando por segundo, el total baja a unos US$0,48: la unidad de tasación es parte del precio aunque no aparezca en el folleto. Y el registro A-1006 no se perdió: quedó en cuarentena, esperando que alguien averigüe de quién es la línea `025550999`.

## Cobro en línea frente a cobro fuera de línea

Todo lo anterior ocurre **después** de la llamada: la red anota, la mediación limpia, la tarificación valora y la factura cobra semanas más tarde. A eso se le llama **cobro fuera de línea** (*offline charging*), y es el modelo natural del **postpago** (*postpaid*), donde el cliente usa primero y paga después. Si la mediación tarda un día, no pasa nada: la factura sale igual en su fecha.

Hay servicios en los que esperar no sirve. Si un cliente tiene US$3 de saldo, la red no puede dejarlo hablar una hora y averiguar después que no le alcanzaba. Para eso existe el **cobro en línea** (*online charging*): antes de que la llamada empiece, la red le pregunta a un **OCS** (*Online Charging System*, sistema de cobro en línea) si el cliente puede usar el servicio, y el OCS **reserva** (*reserves*) una porción de saldo, por ejemplo cinco minutos. Mientras la llamada sigue, la red va pidiendo nuevas porciones; cuando cuelga, informa lo usado y el OCS **descuenta** (*debits*) lo justo y libera el resto. Si el saldo se acaba, el OCS contesta «no hay más» y la red corta.

En las redes móviles, esa conversación usa el protocolo **Diameter** con su aplicación de control de crédito, definida en la **RFC** 8506 (*Request for Comments*, la serie de normas técnicas de Internet), con tres pedidos: uno inicial, varios de actualización y uno final. En las redes móviles de quinta generación (**5G**), la misma función la cumple la **CHF** (*Charging Function*, función de cobro), que atiende tanto el cobro en línea como el fuera de línea; por eso se habla de **cobro convergente** (*convergent charging*). La arquitectura de cobro de la telefonía móvil la describe la norma 3GPP TS 32.240.

*Diagrama: **Cobrar después o cobrar mientras.** Dos diagramas de secuencia lado a lado, con la red y el sistema de cobro como participantes y el tiempo corriendo hacia abajo. A la izquierda, fuera de línea: la llamada empieza y termina sin preguntarle nada a nadie (①), la red escribe el CDR (②), y horas después la mediación lo recoge y la tarificación lo valora (③); el cobro llega en la factura. A la derecha, en línea: antes de conectar, la red pide permiso y el OCS reserva cinco minutos del saldo (①); a los cinco minutos, la red informa lo usado y pide más (②); al colgar, informa el final y el OCS descuenta lo justo y libera el resto (③); si el saldo se acabara, el OCS contestaría «no hay más» y la red cortaría (línea punteada). Abajo de cada lado, quién asume el riesgo: el operador en el primero, nadie en el segundo.* ([ver el diagrama](https://aaramirez.github.io/bss/06-mediacion-y-tarificacion.html#06-diagrama-3))

La diferencia no es solo técnica. Fuera de línea, **el operador presta**: entrega el servicio y confía en que le paguen. En línea, **el cliente paga antes** y la red nunca entrega más de lo que hay. Por eso el cobro en línea es el corazón del **prepago** (*prepaid*), y por eso en prepago el corte del servicio no lo decide la cobranza sino el propio OCS, en el momento en que el saldo llega a cero. El capítulo 8 recorre ese modelo con la línea «Prepago 200» de Diego Salas.

## Internet de tarifa plana: dónde sí importa el uso

Los planes de Internet de Fibra Ejemplo son de **tarifa plana** (*flat rate*): Carmen paga US$45 por «Hogar 500» use diez gigabytes o mil. ¿Para qué sirve entonces medir el uso de Internet? Más de lo que parece, en cuatro lugares.

**La voz.** Es el uso que sí se cobra, y es el ejemplo de todo este capítulo. Aunque el Internet sea plano, cada llamada a celular, de larga distancia o internacional pasa por la mediación y la tarificación.

**Los excedentes.** Algunos operadores venden planes con un **tope de datos** (*data cap*) o con una **política de uso razonable** (*fair use policy*): pasado cierto consumo en el mes, cobran un excedente o bajan la velocidad. Para eso, la mediación suma los registros de contabilidad de cada cliente durante el ciclo, y un contador mal leído (sumar los avisos intermedios en lugar de tomar el último, como advierte el curso BNG) le cobra a un cliente un consumo que nunca tuvo. Fibra Ejemplo no tiene topes en sus planes de hogar, pero el mecanismo es el mismo.

**La IP fija.** Se cobra como un cargo recurrente de US$10 al mes, no por uso. Pero los registros de uso sirven para comprobarla: la contabilidad de RADIUS dice qué dirección tuvo cada sesión, y la mediación, al enriquecer, puede comparar esa dirección con los productos del cliente. Una sesión que usa una dirección del bloque de IP fijas sin un producto «IP fija» en su cuenta es una fuga de ingresos que solo se ve cruzando los dos datos, como en el capítulo 11.

**Los enlaces de empresa.** Muchos contratos de empresa no son planos. Un esquema común es el **percentil 95** (*95th percentile billing*, también llamado facturación por ráfagas, *burstable billing*): el operador mide el tráfico del enlace cada cinco minutos, ordena todas las mediciones del mes, descarta el 5 % más alto y cobra según la más alta de las que quedan. Así, el cliente puede tener picos cortos sin pagarlos, pero si usa mucho de forma sostenida, paga más. En un mes de 30 días hay 8.640 mediciones de cinco minutos; se descartan las 432 más altas, unas 36 horas de picos, y la que queda arriba es la que se cobra. Esas mediciones no vienen de RADIUS sino de los contadores de tráfico de los routers, que la mediación también recoge.

*Diagrama: **El percentil 95 de un enlace de empresa.** Un gráfico de barras: las mediciones de tráfico de cinco minutos de un mes, ordenadas de menor a mayor de izquierda a derecha. Casi todas están entre 15 y 60 Mbps; en el extremo derecho, una franja sombreada marca el 5 % más alto, con picos de hasta 300 Mbps, que se descartan. Una línea horizontal naranja marca la medición que queda en el percentil 95, 68 Mbps, que es la que se cobra. A la derecha, para comparar, el promedio (35 Mbps) y el máximo (300 Mbps): cobrar por el máximo castigaría al cliente por diez minutos de pico; cobrar por el promedio premiaría al que satura el enlace todas las tardes.* ([ver el diagrama](https://aaramirez.github.io/bss/06-mediacion-y-tarificacion.html#06-diagrama-4))

Hay un quinto uso, que no es de facturación pero sale del mismo lugar: mostrarle al cliente su consumo en la app, responder un reclamo («según ustedes casi no uso Internet») y entregarle al regulador las estadísticas que pida. Todo eso lee de la mediación.

## Registros perdidos, duplicados o tardíos

Un registro que sale de la red puede llegar a la factura de tres maneras equivocadas, y cada una cuesta dinero o un cliente.

**Perdido.** El registro nunca llega. Las causas son prosaicas: un archivo que la mediación no recogió porque la central cambió el nombre de los archivos después de una actualización; una carpeta llena que dejó de recibir; una regla de filtro mal escrita que descarta llamadas válidas; registros que entraron a la cuarentena y nadie revisó jamás. El uso perdido no genera ningún reclamo, porque nadie llama para pedir que le cobren. Solo se encuentra comparando totales: los registros que escribió la central contra los que recibió la mediación, y los que salieron de la mediación contra los que entraron a la factura.

**Duplicado.** El registro llega dos veces y se cobra dos veces. El cliente sí reclama, y con razón: el capítulo 7 muestra cómo un archivo cargado dos veces termina en miles de notas de crédito. La defensa es la etapa de duplicados, con una clave bien elegida y una memoria lo bastante larga: si la mediación solo recuerda las claves de las últimas 24 horas, un archivo reenviado tres días después pasa como nuevo.

**Tardío.** El registro llega, pero después del cierre del ciclo. La llamada de Carmen del 7 de enero a las 23:58 pertenece a la factura del 8 de enero, pero si su archivo llega a las 03:00, cuando la facturación ya cerró, queda para la factura del 8 de febrero. No se pierde, pero aparece en un período que el cliente no reconoce, y si llega meses tarde, la regla de muchos operadores, y a veces la del regulador, es no cobrarla. Por eso la facturación espera unas horas a los últimos archivos antes de cerrar el ciclo, y por eso las bolsas de minutos se calculan con la fecha de la llamada y no con la de llegada.

*Diagrama: **Tres formas de llegar mal.** Una línea de tiempo con el ciclo del día 8 de Carmen, del 8 de diciembre al 7 de enero, y el cierre del ciclo marcado en la madrugada del 8 de enero. Tres carriles. En el de arriba, perdido: un archivo de la central nunca llega a la mediación; una cruz roja y, al costado, el control que lo detecta, la secuencia de archivos con un hueco. En el del medio, duplicado: el mismo archivo llega dos veces; el segundo se aparta por la clave repetida. En el de abajo, tardío: una llamada del 7 de enero a las 23:58 cuyo archivo llega a las 03:00, después del cierre, y una flecha que la lleva a la factura siguiente. Debajo de cada carril, quién lo nota primero: nadie, el cliente y el cliente, otra vez.* ([ver el diagrama](https://aaramirez.github.io/bss/06-mediacion-y-tarificacion.html#06-diagrama-5))

Los controles que atajan estos tres problemas son siempre del mismo tipo: **contar y comparar**. Contar los archivos y buscar huecos en la secuencia. Contar los registros en cada etapa y explicar cada diferencia. Medir la antigüedad de la cuarentena y no dejar que nada se quede ahí más de unos días sin dueño. Comparar el uso de cada día con el del mismo día de la semana anterior: una caída del 30 % en las llamadas a celulares de un martes no es un cambio de hábitos, es un archivo que falta. Esos controles son parte del aseguramiento de ingresos que desarrolla el capítulo 11.

> **Un caso real.** Un operador FTTH de la región actualizó el software de su núcleo de voz un fin de semana. Todo funcionó: las llamadas salían, se oían bien y nadie reclamó. Pero la versión nueva escribía los archivos de CDR con un nombre ligeramente distinto, y la mediación, que buscaba archivos con el nombre viejo, simplemente no los veía. Durante casi tres semanas, las llamadas a celulares y de larga distancia de una de sus ciudades no llegaron a la factura. Lo descubrió el control que comparaba el uso diario con el de la semana anterior, cuando alguien por fin miró el informe. Los archivos seguían en el servidor y se pudieron procesar tarde, pero buena parte de ese uso quedó fuera de las facturas del ciclo y se cobró un mes después, con llamadas de clientes sorprendidos. Desde entonces, cualquier cambio en un equipo que produce registros de uso incluye una prueba de punta a punta: hacer una llamada y verla salir tarificada.

> **En la práctica.** Si trabajas en atención y un cliente dice que le cobraron dos veces una llamada, pide el detalle con la hora y la duración: dos líneas idénticas casi siempre son un duplicado de la mediación, y conviene avisar, porque probablemente no le pasó solo a él. Si trabajas en finanzas, el ingreso por voz de un mes que cae sin razón comercial es la primera pista de registros perdidos. Si trabajas en la red, cualquier cambio en un equipo que escribe registros de uso (una actualización, un cambio de reloj, un equipo nuevo) es también un cambio en la facturación: avisa a quien opera la mediación antes, no después.

Lo que te llevas de este capítulo: **lo que no se mide bien no se cobra bien: la mediación es la aduana entre la red y la factura.**

### Pruébate

- **¿Qué hace la mediación que no hace la tarificación?**
  Respuesta: Recoge los registros de todos los equipos, los valida, los pone en un formato común, quita los duplicados y los asigna a un cliente y una cuenta. La tarificación solo recibe registros ya limpios y les pone precio.
- **Carmen habla 265 segundos con un celular. ¿Cuánto cuesta en Fibra Ejemplo y por qué?**
  Respuesta: US$0,25: se cobra por minuto iniciado, así que 265 segundos son 5 minutos, a US$0,05 cada uno.
- **¿Qué es un registro huérfano y por qué no se borra?**
  Respuesta: Un registro cuya línea no aparece en ningún producto activo del BSS. No se borra porque puede ser un alta sin cerrar, una baja que la red no apagó o una línea de prueba: va a la cuarentena hasta que alguien encuentre su dueño, y si se borra, ese uso se pierde.
- **¿Qué diferencia hay entre el cobro en línea y el cobro fuera de línea?**
  Respuesta: Fuera de línea, la red anota el uso y se cobra después, en la factura: es el postpago. En línea, la red pide permiso al OCS antes y durante el uso, y el OCS descuenta del saldo y puede cortar cuando se acaba: es el prepago.
- **Una llamada del 7 de enero a las 23:58 llega a la mediación a las 03:00 del 8, después del cierre del ciclo. ¿Qué pasa?**
  Respuesta: Es un registro tardío: no entra en la factura del 8 de enero y queda para la del 8 de febrero. No se pierde, pero aparece en un período que el cliente no espera.
- **¿Para qué se miden los registros de uso de Internet si los planes son de tarifa plana?**
  Respuesta: Para los excedentes de planes con tope, para comprobar que quien usa una IP fija la tiene contratada, para cobrar enlaces de empresa por percentil 95 y para mostrar el consumo al cliente y al regulador.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los códigos de causa de liberación de una llamada (como el 16) y quién los define?
   Pista: busca «Q.850 cause codes».
2. ¿Cómo se liquidan entre operadores las llamadas que empiezan en una red y terminan en otra, y qué es un cargo de terminación?
   Pista: busca «interconexión cargo de terminación móvil» y el regulador de tu país.
3. ¿Qué es ASN.1 y por qué las normas de telecomunicaciones lo prefieren a un formato de texto como CSV?
   Pista: busca «ASN.1 BER codificación».
4. ¿Por qué los sistemas guardan las fechas en UTC y qué problemas trae el horario de verano en los registros de uso?
   Pista: busca «UTC timestamps daylight saving bugs».
5. ¿Qué es SNMP y cómo lee un sistema los contadores de tráfico de la interfaz de un router?
   Pista: busca «SNMP ifHCInOctets».

### Para saber más

- [TMF635 Usage Management: especificación en GitHub (TM Forum, inglés)](https://github.com/tmforum-apis/TMF635_UsageManagement) · norma
- [RFC 8506: Diameter Credit-Control Application (inglés)](https://www.rfc-editor.org/rfc/rfc8506) · norma
- [Call detail record (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Call_detail_record) · lectura
- [Burstable billing: la facturación por percentil 95 (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Burstable_billing) · lectura
- [Voz sobre IP, capítulo 22 de Cómo funciona un telco](https://aaramirez.github.io/telco/22-voz-sobre-ip.html) · lectura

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

---

# Aseguramiento de ingresos y fraude: las fugas del negocio

*Una casa navega a 1.000 megas y no figura en ninguna factura. Nadie reclama, porque quien se beneficia no va a llamar. Este capítulo muestra dónde se escapa el dinero de un operador, cómo se encuentran las fugas cruzando la red con el negocio, quién responde por cada una y en qué se distingue un error de un fraude.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html.

Son las tres de la mañana en Fibra Ejemplo. Una hora antes, el inventario del **OSS** (*Operations Support Systems*, sistemas de soporte a la operación), los sistemas que operan la red, leyó todas las **OLT** (*Optical Line Terminal*, terminal de línea óptica), los equipos de la central que atienden a todas las casas de una zona, y anotó qué **ONT** (*Optical Network Terminal*, terminal de red óptica), el equipo de fibra de cada casa, está conectada en cada puerto. Ahora otro programa toma esa lista, la de los productos activos del **BSS** (*Business Support Systems*, sistemas de soporte al negocio) y la de los cargos del último ciclo de facturación, y las cruza casa por casa. En Las Acacias, casi todo cuadra. Carmen Díaz, en la casa 214, aparece en las tres listas con el mismo plan: «Hogar 500 + Voz». Elena Paredes, también, con «Hogar 500», el plan al que subió en noviembre. Pero hay una ONT en la casa 103 que navega con el perfil de 1.000 megas y no tiene contrato ni factura. Y hay una casa, la 140, que paga todos los meses un servicio que la red ya no le entrega.

Ninguno de esos dos casos sale en un reporte de facturación, porque lo que no se factura no figura, y lo que se factura de más parece un ingreso normal. Solo aparecen cuando alguien cruza listas de sistemas distintos. Ese trabajo tiene nombre: **aseguramiento de ingresos** (*revenue assurance*), la disciplina que busca el dinero que el operador gana pero no cobra, y el que cobra sin haberlo ganado. Junto a ella vive la **gestión del fraude** (*fraud management*), que persigue a quien usa el servicio con la intención de no pagarlo.

> **Imagínalo así.** Piensa en un cine. La boletería vende entradas, el portero las corta y la sala tiene butacas. Al final de la función, el gerente hace tres conteos: cuántas entradas vendió la boletería, cuántas cortó el portero y cuántas butacas estaban ocupadas. Si hay más butacas ocupadas que entradas cortadas, alguien entró sin pagar: por una puerta trasera abierta (un error) o porque el portero dejó pasar a sus amigos (un fraude). Si hay más entradas que butacas, alguien pagó y no pudo entrar, y volverá a reclamar. Ningún conteo por sí solo dice nada: el problema aparece en la diferencia entre dos.

En el operador, la boletería es la facturación, el portero es el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente) con el inventario de productos, que registran lo contratado, y las butacas son la red. El aseguramiento de ingresos es el gerente que cuenta las tres cosas cada noche.

## Dónde se escapa el dinero

El capítulo 34 de «Cómo funciona un telco», [«BSS: del producto a la factura»](https://aaramirez.github.io/telco/34-bss.html), ya presentó la diferencia: el fraude es intencional; la **fuga de ingresos** (*revenue leakage*), no. Una fuga es un error de proceso o de sistemas por el que un servicio entregado no se cobra, o se cobra mal.

El dinero de un operador recorre una cadena que la industria llama **de la orden al cobro** (*order to cash*): se vende, se pide, se activa en la red, se usa, se factura y se cobra. Cada eslabón lo maneja un sistema distinto, y cada unión entre dos sistemas es un punto por donde el dinero puede escaparse. Las fugas se agrupan en tres familias.

**Activo sin facturar.** La red entrega un servicio que el negocio no cobra. Es la fuga más cara, porque se repite cada mes hasta que alguien la ve. Nace de muchas formas: un alta de prueba que el técnico dejó funcionando, una cuenta de facturación mal creada que el ciclo salta sin avisar, una baja que se cerró en el BSS pero nunca llegó a la red, un cambio de plan que se aplicó en el **BNG** (*Broadband Network Gateway*, puerta de enlace de banda ancha), el equipo que le pone a cada cliente la velocidad de su plan, pero no en la facturación.

**Facturado sin cobrar.** La factura sale bien, pero el dinero no llega. Una parte es mora normal, que es tema de la cobranza del capítulo 10. Otra parte sí es fuga: un pago que no se aplica a ninguna cuenta, una política de suspensión que no se ejecuta (el cliente no paga y sigue navegando a toda velocidad), o la ONT que no se devuelve en la baja y que nadie cobra. En Fibra Ejemplo la ONT se entrega en comodato y cuesta US$60 si no vuelve: cada baja sin equipo devuelto y sin ese cargo son US$60 perdidos.

**Descuentos y precios mal aplicados.** El cliente paga, pero menos de lo que dice el contrato: una promoción que nunca vence, un precio viejo que sigue en una tabla, un ajuste manual sin aprobación. Carmen compró «Hogar 500 + Voz» con la promoción web de diciembre: US$39 los tres primeros meses en lugar de US$52. Si la promoción quedó cargada sin fecha de fin, Carmen paga US$39 para siempre, no se queja y el operador pierde US$13 al mes.

Hay una cuarta familia que no es una pérdida para el operador sino para el cliente: el **facturado sin servicio**, el cliente que paga algo que la red no le entrega. Parece una buena noticia para la caja, pero tarde o temprano el cliente lo descubre, exige la devolución y se va, y en muchos países es una infracción ante el regulador. El aseguramiento de ingresos busca las diferencias en los dos sentidos.

*Diagrama: **Por dónde se escapa el dinero, de la orden al cobro.** Seis eslabones de izquierda a derecha: venta, pedido, activación en la red, uso, factura y cobro, cada uno con el sistema que lo maneja (el CRM, la gestión de pedidos, el OSS, la mediación, la facturación y los pagos). Entre cada par de eslabones, una gota marca una fuga típica: el descuento sin fecha de fin, el servicio activo sin pedido o la baja sin desactivar, la velocidad mayor que la cobrada, el servicio activo que no abre la factura o el uso que no llega, y el pago sin aplicar o la ONT que no se devuelve. Debajo de cada gota, el cruce que la detecta. Abajo, en un recuadro punteado, la fuga al revés: el cliente facturado sin servicio.* ([ver el diagrama](https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html#11-diagrama-1))

Una idea ordena todo lo demás: **las fugas viven entre sistemas, no dentro de ellos.** La facturación puede sumar perfecto y el OSS puede activar perfecto, y aun así el operador pierde dinero si lo que activó uno nunca llegó al otro. Por eso el aseguramiento de ingresos no revisa un sistema: cruza dos o tres.

## Cruzar la red con el negocio

El cruce más importante de un operador de fibra compara tres listas: lo que la red ve, lo que el BSS cree que vendió y lo que la facturación cobró.

### Las tres listas y de dónde salen

**Lo que la red ve.** El inventario del OSS lee cada noche las OLT y anota qué ONT está conectada en qué puerto, con su número de serie. Ese descubrimiento, y la conciliación del inventario contra la red, son tema del curso [OSS: los sistemas que operan la red](https://aaramirez.github.io/oss/temario.html). Además, el **RADIUS** (*Remote Authentication Dial-In User Service*, servicio de autenticación remota de usuarios), el servidor que autoriza cada sesión, sabe qué política de velocidad le aplicó el BNG a cada cliente (`PLAN-200`, `PLAN-500`) y registra el consumo de cada sesión con su **contabilidad** (*accounting*), explicada en el capítulo [«RADIUS»](https://aaramirez.github.io/bng/05-radius.html) del curso BNG.

**Lo que el BSS vendió.** El **inventario de productos** (*product inventory*) del BSS guarda cada producto que tiene cada cliente, con su estado (activo, suspendido, terminado), su precio, su cuenta de facturación y el servicio técnico que lo realiza. TM Forum define esa información en una de sus **Open API** (interfaces de programación, *Application Programming Interfaces*, publicadas para que todos los sistemas la describan igual), la **TMF637** (*Product Inventory*, inventario de productos); el servicio del OSS, en la **TMF638** (*Service Inventory*, inventario de servicios), y la factura, en la **TMF678** (*Customer Bill Management*, gestión de facturas).

**Lo que la facturación cobró.** Los cargos del último ciclo, cuenta por cuenta: qué plan se cobró, a qué precio, con qué descuento.

### La llave del cruce

Cruzar dos listas exige un dato que esté en las dos y que identifique lo mismo: la **llave** (*key*) del cruce. Elegirla es la mitad del trabajo. El número de serie de la ONT (`EJMP0002D214` para Carmen) está en la red y en el inventario del OSS, pero no en la factura. El número de cliente (el 48214) está en el BSS y en la factura, pero la OLT no lo conoce. La cadena se arma por tramos: la serie lleva al servicio del OSS (`SRV-48214-01`); el servicio, al producto del BSS que lo realiza; el producto, a la cuenta de facturación (`CF-48214`) y a sus cargos.

Una llave mal cuidada produce **falsos positivos** (*false positives*): alarmas sobre casos que en realidad están bien. En la casa 231 de Las Acacias, la ONT instalada es la `EJMP0002E531`, pero la orden se cargó con la `EJMP0002E351`. Si el cruce va solo por número de serie, aparecen dos alarmas: una ONT que navega sin contrato y un contrato sin ONT. El dinero está bien, porque el cliente paga lo que usa; lo que está mal es un dato. Por eso, antes de cruzar, el motor **normaliza** (*normalizes*) las llaves (mayúsculas, ceros a la izquierda, espacios) y, cuando una fila no cruza, intenta una segunda llave, como la dirección o el puerto, antes de dar la alarma.

*Diagrama: **La conciliación nocturna, mensaje por mensaje.** Seis participantes: la red (las OLT y el RADIUS), el inventario del OSS, el inventario de productos del BSS, la facturación, el motor de conciliación y la bandeja de casos; el tiempo corre hacia abajo. En la lectura (① a ④), el inventario del OSS recibe de la red las ONT en línea y las políticas de cada sesión, y el motor pide los servicios activos al OSS, los productos activos al BSS y los cargos del ciclo a la facturación. En el cruce (⑤ y ⑥), el motor normaliza las llaves, cruza las tres listas y descarta las excepciones conocidas, como una mudanza en curso. En los casos (⑦ y ⑧), cada diferencia abre un caso con monto y dueño, y el dueño lo corrige en su sistema. En la confirmación (⑨), la corrida de la noche siguiente comprueba que la diferencia desapareció. A la derecha, cuánto tarda cada fase.* ([ver el diagrama](https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html#11-diagrama-2))

### Qué sale del cruce

Con tres listas hay siete combinaciones posibles para cada casa, y cada una cuenta una historia distinta:

| Red | BSS | Factura | Qué significa | Ejemplo en Las Acacias |
|---|---|---|---|---|
| sí | sí | sí | Todo cuadra (falta comparar el plan y el precio) | Carmen, casa 214 |
| sí | no | no | Navega sin contrato: alta de prueba, baja que no llegó a la red o fraude | Casas 103 y 126 |
| sí | sí | no | Contrato que no se factura: cuenta mal creada | Diego Fuentes, casa 221 |
| sí | no | sí | Raro: el BSS perdió el producto pero la factura sigue (datos rotos) | — |
| no | sí | sí | Facturado sin servicio: baja o mudanza que no se cerró en el BSS | Casa 140 |
| no | no | sí | Baja cerrada, pero la facturación siguió cobrando | Nora Vidal, casa 203 |
| no | sí | no | Contrato sin red ni factura: pedido trabado o baja a medias | — |

El cruce también compara **atributos**: la política del BNG contra el plan facturado (la casa 52, de Ana Torres, subió a 500 megas con un **CoA** (*Change of Authorization*, cambio de autorización), el mensaje que cambia la velocidad de una sesión abierta sin cortarla, pero la facturación sigue cobrando «Hogar 200»), el estado (Marcos Ibáñez, en la casa 37, figura suspendido en el BSS: la red debe tenerlo a 1 Mbps y con el portal cautivo, y si no, la suspensión no se ejecutó) y el precio contra el catálogo (una promoción que debía vencer).

Y hay diferencias que son **excepciones conocidas**: durante la mudanza de Carmen a Los Pinos, el OSS tiene dos juegos de recursos ocupados por unas horas, uno en cada barrio, y el BSS factura uno solo. El motor no levanta la alarma mientras esa orden de mudanza siga abierta.

> **Laboratorio interactivo: Encuentra la fuga**
>
> Doce casas de Las Acacias, con lo que dice de cada una la red, el CRM y la facturación. Enciende los cruces uno por uno y mira qué filas se marcan; después elige, para cada casa, qué tipo de diferencia es. La lectura suma cuánto se escapa por mes y cuánto habría que devolver.
>
> Las tres listas de la madrugada del 3 de abril. Precios de ejemplo, mensuales y con el impuesto incluido; a Carmen se le suman sus llamadas. Las casas sin nombre son vecinos de Las Acacias inventados para este laboratorio.
>
> Se usa en la página: https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html#11-lab-1

### Práctica (en la terminal): Cruza dos listas en la terminal

Vas a hacer, con cinco números de serie inventados, lo que el motor de conciliación hace con cien mil: crear la lista de la red y la de la facturación, y pedirle a la computadora lo que está en una y no en la otra. No toca ninguna red ni ningún sistema; los archivos quedan en la carpeta donde abras la terminal.

```
# Windows (PowerShell)
Set-Content red.txt EJMP0002D214,EJMP0001A2B3,EJMP0002D103,EJMP0002D221,EJMP0002D126
Set-Content facturacion.txt EJMP0002D214,EJMP0001A2B3,EJMP0002D140
Compare-Object (Get-Content red.txt) (Get-Content facturacion.txt)
Add-Content facturacion.txt ejmp0002d221
Compare-Object (Get-Content red.txt) (Get-Content facturacion.txt)
Remove-Item red.txt,facturacion.txt

# macOS y Linux
printf '%s\n' EJMP0002D214 EJMP0001A2B3 EJMP0002D103 EJMP0002D221 EJMP0002D126 > red.txt
printf '%s\n' EJMP0002D214 EJMP0001A2B3 EJMP0002D140 > facturacion.txt
comm -23 <(sort red.txt) <(sort facturacion.txt)
comm -13 <(sort red.txt) <(sort facturacion.txt)
echo ejmp0002d221 >> facturacion.txt
comm -23 <(sort red.txt) <(sort facturacion.txt)
rm red.txt facturacion.txt
```

1. Crea las dos listas con los dos primeros comandos: son archivos de una columna.
2. Corre el cruce. En PowerShell, `<=` marca lo que solo está en la red y `=>` lo que solo está en la facturación. En macOS y Linux, `comm -23` lista lo que solo está en la primera lista y `comm -13`, lo que solo está en la segunda.
3. Agrega a la facturación la serie `ejmp0002d221`, en minúsculas, y vuelve a cruzar. ¿La reconoció?
4. Borra los archivos con el último comando.

**Qué observar:** tres series navegan sin factura (las casas 103, 221 y 126) y una se factura sin estar en la red (la 140). Ninguna de las dos listas, por sí sola, muestra ese problema. En el paso 3, `comm` no reconoce la serie en minúsculas como la misma, y `Compare-Object` sí, porque compara sin distinguir mayúsculas: dos herramientas, dos resultados con los mismos datos. Por eso el motor normaliza las llaves antes de cruzar. Con millones de filas se usa una base de datos y un cruce en **SQL** (*Structured Query Language*, lenguaje de consulta estructurado), pero la idea es exactamente esta.

### Práctica (en el navegador): Mira qué guarda un producto en la Open API TMF637

Vas a abrir la definición pública de la API de inventario de productos de TM Forum y a buscar los campos que usa un cruce. Solo se lee: es un archivo de texto en GitHub, sin registro.

1. Abre [la definición TMF637 v4.0.0 en GitHub](https://github.com/tmforum-apis/TMF637_ProductInventory/blob/main/TMF637-ProductInventory-v4.0.0.swagger.json).
2. Busca en la página (Ctrl+F o Cmd+F) `"Product": {` y recorre sus campos.
3. Busca `realizingService`, `billingAccount`, `productPrice` y `terminationDate`.
4. Busca `ProductStatusType` y anota los estados posibles.

**Qué observar:** un producto guarda, en el mismo registro, el servicio técnico que lo realiza (`realizingService`), la cuenta que lo paga (`billingAccount`), su precio (`productPrice`) y su fecha de fin (`terminationDate`). Son las llaves y los atributos del cruce. Entre los estados verás `active`, `suspended` y `terminated`: un producto `terminated` con un servicio que sigue activo en el OSS es una baja que no llegó a la red.

## Controles, indicadores y quién responde

Encontrar una fuga una vez no basta: hay que evitar que vuelva. Para eso el aseguramiento de ingresos se organiza en **controles** (*controls*): cruces o revisiones que corren con una frecuencia fija, que tienen un indicador que se mide y un dueño que responde cuando el indicador se sale de su rango.

TM Forum, la asociación de la industria (capítulo 2), tiene una serie de guías dedicadas a esta disciplina, la **GB941** (*Revenue Assurance*), con indicadores y un modelo de madurez. En su mapa de procesos, **eTOM** (*enhanced Telecom Operations Map*, mapa mejorado de operaciones de telecomunicaciones), el aseguramiento de ingresos aparece en la gestión de riesgos de la empresa, junto al fraude y la auditoría, no dentro de la facturación. El lugar importa: quien vigila a la facturación no puede depender de ella.

Un juego mínimo de controles para un operador como Fibra Ejemplo se ve así:

| Control | Qué cruza | Cada cuánto | Indicador | Quién corrige |
|---|---|---|---|---|
| Activo sin facturar | Red, productos del BSS y cargos del ciclo | Cada noche | Servicios activos sin cargo | Facturación o pedidos, según dónde se rompió |
| Plan distinto | Política del BNG y plan facturado | Cada noche | Servicios con más velocidad que la cobrada | Gestión de pedidos |
| Bajas completas | Bajas del BSS y servicios terminados en el OSS | Cada noche | Bajas sin desactivar después de 48 horas | Operaciones (OSS) |
| Equipos devueltos | Bajas, ONT recibidas y cargos de US$60 | Semanal | Bajas sin equipo ni cargo | Logística y facturación |
| Uso completo | Registros de la central de voz y registros tarificados | Por lote | Registros recibidos frente a facturados | Mediación |
| Descuentos con fin | Descuentos activos y fechas del catálogo | Antes de cada ciclo | Descuentos sin fecha de fin o vencidos | Mercadeo y catálogo |
| Suspensiones ejecutadas | Clientes suspendidos en el BSS y su política en la red | Cada noche | Suspendidos que navegan a toda velocidad | Cobranza y OSS |
| Ajustes manuales | Notas de crédito y aprobaciones | Semanal | Ajustes sin aprobación, por usuario | Control interno |

Tres reglas hacen que esta tabla funcione.

**Quien detecta no es quien corrige.** El equipo de aseguramiento de ingresos encuentra la diferencia, la cuantifica y abre el caso; el área dueña del proceso lo corrige en su sistema. Si el mismo equipo detectara y corrigiera, nadie se enteraría de que el proceso de origen sigue roto, y la fuga volvería el mes siguiente.

**Cada caso lleva monto y plazo.** Un caso que dice «hay diferencias en Las Acacias» no se resuelve nunca. Uno que dice «Diego Fuentes, casa 221, cuenta `CF-48221`, Hogar 500 activo sin cargo desde hace dos ciclos, US$45 por mes, dueño: facturación, plazo: viernes» se resuelve esta semana.

**Se mide lo detectado, lo recuperado y lo prevenido.** Lo **detectado** es el valor de las fugas encontradas; lo **recuperado**, lo que se logró cobrar de lo pasado (a veces se puede refacturar, casi nunca todo); lo **prevenido**, lo que se habría perdido en los meses siguientes si no se corregía. El indicador que resume todo es la **fuga como porcentaje del ingreso**: en un operador mediano, un solo punto del ingreso es mucho dinero, y el laboratorio de abajo lo muestra.

*Diagrama: **Siete combinaciones, siete historias.** Tres círculos que se superponen: la red, el BSS y la facturación. Cada una de las siete zonas tiene su nombre y su color: en el centro, donde están las tres, todo cuadra; donde están la red y el BSS sin la factura, el contrato que no se factura; donde está solo la red, el servicio sin contrato; donde están el BSS y la factura sin la red, el facturado sin servicio; y así las demás. Las zonas en naranja son dinero que se pierde; las de color tierra, dinero que se cobra de más y hay que devolver; la gris, datos rotos que hay que revisar. A la derecha, el área que corrige cada zona.* ([ver el diagrama](https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html#11-diagrama-3))

Mueve los números de un operador y mira qué significa un punto de fuga en un año, y cuánto cambia si se detecta en un mes o en doce.

> **Laboratorio interactivo: Cuánto se pierde**
>
> Mueve el número de clientes, el ingreso promedio por cliente, el porcentaje de fuga y los meses que tarda en detectarse. Mira cuánto dinero se escapa en un año, cuánto se recupera y cuánto se pierde para siempre, y compáralo con lo que cuesta un equipo de aseguramiento de ingresos.
>
> Todos los números son de ejemplo. La fuga se mide sobre el ingreso facturable sin impuestos, y el gráfico supone que, una vez detectada, la causa se corrige y la fuga se detiene.
>
> Se usa en la página: https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html#11-lab-2

## Fraude de suscripción, de identidad e interno

Una fuga es un error; el **fraude** (*fraud*) es intencional. Alguien usa el servicio sabiendo que no lo va a pagar, o se lo carga a otro. En la fibra residencial aparecen tres tipos.

**Fraude de suscripción** (*subscription fraud*). Alguien contrata con la idea de no pagar nunca: usa el servicio dos o tres meses, mientras corren los avisos y la suspensión, y desaparece con la ONT. La señal típica es el **impago de la primera factura** (*first payment default*): un cliente que no paga ni una sola vez no es un moroso, es casi siempre un fraude. Un alta como la de Carmen, por la web, pasadas las 20:00 de un miércoles, sin vendedor que vea a la persona, es cómoda para el cliente honesto y también para el que no lo es.

**Fraude de identidad** (*identity fraud*). Una variante del anterior en que el contrato se firma con los datos de otra persona, real, que se entera cuando le llega la cobranza. Por eso el alta valida la identidad antes de aceptar el pedido (capítulos 3 y 5): documento, dirección, a veces una foto o una verificación contra una fuente externa.

**Uso indebido del servicio.** El cliente paga, pero usa el servicio de una forma que el contrato no permite: revende un plan residencial a todo un edificio, o alguien conecta una ONT clonada, con la serie de otro cliente, en otra caja. Las señales salen de la red: una serie que aparece en dos puertos, una cuenta con un tráfico enorme y constante las 24 horas.

El **fraude interno** (*internal fraud*) es el más incómodo, porque lo comete alguien de la casa: un técnico que deja activa un alta «de prueba» para un vecino, un vendedor que carga un descuento sin autorización, alguien de atención que aplica notas de crédito a conocidos, un empleado que cierra una baja en el BSS pero no en la red. Se combate con tres herramientas. La **segregación de funciones** (*segregation of duties*): quien vende no aprueba el descuento, y quien aprueba un ajuste no es quien lo carga. El **registro de auditoría** (*audit log*): cada cambio queda anotado con quién lo hizo, cuándo y desde dónde. Y los **topes con doble aprobación**: un ajuste chico lo aprueba el supervisor; uno grande, dos personas.

*Diagrama: **Un alta sospechosa, mensaje por mensaje.** Cinco participantes: el canal web, la gestión de pedidos, el motor de reglas de fraude, la bandeja del analista y el OSS. En la venta (① y ②), el cliente envía un alta y el pedido pide una evaluación. En la evaluación (③ y ④), el motor revisa reglas como «tres altas con el mismo documento en un mes» o «dirección ya marcada por impago», calcula un puntaje y decide: aprobar, revisar o rechazar. En la revisión (⑤ y ⑥), un alta dudosa va a la bandeja; el analista llama, pide un documento y decide. En la entrega (⑦), solo un alta aprobada baja al OSS como orden de servicio. A la derecha, el costo de equivocarse en cada sentido: dejar pasar un fraude o perder un cliente honesto.* ([ver el diagrama](https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html#11-diagrama-4))

El motor no corta solo: manda las dudas a una persona. Un falso positivo, un cliente honesto tratado como sospechoso, también cuesta una venta. El equilibrio entre dejar pasar fraudes y espantar clientes es la decisión central de cualquier sistema antifraude. Las reglas, los modelos que asignan el puntaje y la decisión en tiempo real son tema del curso [Motores antifraude](https://aaramirez.github.io/antifraude/temario.html); aquí basta con saber que su resultado entra al pedido como una validación más, y que el aseguramiento de ingresos mira lo que pasa después: cuántas altas aprobadas terminaron en impago de la primera factura.

## El fraude telefónico

La telefonía tiene sus propios fraudes, y el capítulo 22 de «Cómo funciona un telco», [«Voz sobre IP»](https://aaramirez.github.io/telco/22-voz-sobre-ip.html), los explica. En resumen: el **IRSF** (*International Revenue Share Fraud*, fraude de reparto de ingresos internacional), en que alguien entra a una línea, casi siempre adivinando la clave de una central telefónica de empresa, y hace miles de llamadas a números internacionales de tarifa alta de los que cobra una parte; las llamadas perdidas que invitan a devolver la llamada a uno de esos números, y el desvío de llamadas internacionales disfrazadas de locales.

Para el BSS, lo que importa es dónde aparece el daño: en la mediación y en la factura. La línea fija de Carmen, `(02) 555-0148`, paga las llamadas internacionales «según destino». Si alguien la usara para cuatrocientas llamadas a un destino caro en una madrugada, Carmen no podría pagar la factura, y el operador igual tendría que pagarle esas llamadas al operador internacional. Las defensas del lado del negocio son tres: un **límite de gasto por línea** (*spending limit*) que bloquea el destino cuando se supera; destinos de alto riesgo cerrados por defecto, que el cliente abre si los necesita, y un control que vigila los registros de llamadas que salen de la mediación (capítulo 6) y alerta cuando una línea se comporta muy distinto de su costumbre.

## Cambios de precio y de catálogo: la fuga que se crea sola

Hay fugas que nadie provoca: aparecen cuando el negocio cambia y algún sistema no se entera. Los cambios de precio y de catálogo son la fuente más común, porque tocan muchas reglas a la vez y casi siempre con apuro.

**El precio copiado.** Si el precio vive en el catálogo y además en una tabla de la facturación, un aumento que se carga en un solo lugar hace que los clientes nuevos firmen un precio y se les cobre otro (el caso real del capítulo 1). La cura es de arquitectura: el precio tiene un solo dueño, el catálogo del capítulo 4, y los demás lo leen.

**La promoción sin fin.** La promoción web de diciembre de Fibra Ejemplo da un 25 % de descuento los tres primeros meses. Ese «tres meses» tiene que estar en el catálogo como una regla con fecha de fin, calculada para cada cliente desde su alta. Si se cargó como un descuento abierto, o si un vendedor la aplicó a mano como ajuste, el descuento sigue para siempre. A Carmen le corresponde pagar US$39 los tres primeros meses y US$52 desde el cuarto; con la promoción eterna, paga US$117 menos en su primer año, y US$156 menos cada año siguiente.

**Los planes viejos y las reglas generales.** Si se sube el precio «de todos los planes», hay que decidir qué pasa con los clientes de planes que ya no se venden, y dejarlo escrito en el catálogo: lo que no se decide se resuelve solo, casi siempre a favor del cliente.

*Diagrama: **La promoción de Carmen, con fecha de fin y sin ella.** Doce barras, una por cada mes del primer año de Carmen. Las tres primeras valen US$39 en los dos escenarios. Desde el cuarto mes, con la fecha de fin bien cargada, las barras suben a US$52; sin la fecha de fin, se quedan en US$39. La diferencia, en naranja, son US$13 por mes durante nueve meses: US$117 en el primer año solo por Carmen. Precios con el impuesto incluido, sin las llamadas. Abajo, el control que la habría detectado: la lista de descuentos activos con su fecha de fin, revisada antes de cada ciclo.* ([ver el diagrama](https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html#11-diagrama-5))

El control para todo esto es el mismo, y conviene hacerlo costumbre: **ningún cambio de precio o de catálogo sale sin una comparación antes y después.** Antes del cambio, se corre el ciclo de prueba con una muestra de facturas (capítulo 7). Después del primer ciclo con el precio nuevo, se compara, plan por plan, el precio efectivamente facturado con el del catálogo, y se lista todo descuento activo cuya fecha de fin ya pasó o no existe.

> **Un caso real.** Un operador FTTH de la región lanzó una promoción de bienvenida con un descuento por unos meses. En la web se cargó bien, con fecha de fin. En las sucursales, para no esperar a que sistemas la configurara, los vendedores la aplicaron como un ajuste manual en cada cuenta, sin fecha de fin. Nadie lo notó durante más de un año: el ingreso del plan solo parecía un poco más bajo de lo previsto. Lo encontró un control nuevo que listaba los descuentos activos sin fecha de fin. La corrección tuvo dos partes: avisar a los clientes y quitar el descuento desde el ciclo siguiente, sin cobrar lo pasado, y cambiar la regla para que ningún descuento manual se pudiera cargar sin fecha de fin ni sin la aprobación de un supervisor.

## Auditorías y cómo prepararse

Tarde o temprano alguien de afuera pregunta si los ingresos son los que deberían ser: la **auditoría interna** (*internal audit*), el área que revisa por encargo del directorio que los procesos funcionen; la **auditoría externa** (*external audit*), la firma que certifica los estados financieros; o el regulador, que revisa que el operador cobre lo que dice su contrato y nada más. Las tres quieren ver **evidencia** (*evidence*), no promesas.

Lo que suelen pedir:

- **El mapa de controles**: qué riesgos tiene la cadena de la orden al cobro, qué control cubre cada uno y qué riesgos no tienen control.
- **La evidencia de cada corrida**: que el cruce de la noche del 14 de marzo corrió, con cuántas filas, cuántas diferencias y qué se hizo con cada una.
- **Una muestra recalculada**: el auditor elige facturas al azar y las recalcula a mano desde el catálogo, el contrato y el uso. Si su cuenta no coincide con la factura, alguien tiene que explicar por qué.
- **Los cambios y los accesos**: quién cambió precios o promociones, con qué aprobación, y quién puede cargar ajustes o borrar deudas.

Prepararse no es un esfuerzo de la semana anterior: es dejar el rastro mientras se trabaja. Cada control guarda su resultado y no lo pisa con la corrida siguiente. Cada excepción conocida, como la mudanza de Carmen, tiene una razón escrita y una fecha de vencimiento. Cada caso cerrado dice qué se corrigió y dónde.

> **En la práctica.** Las fugas las ve primero quien está más cerca. Si en atención un cliente dice «navego, pero nunca me llegó una factura», no es un cliente con suerte: es un caso para abrir. Si eres técnico, no dejes un alta «de prueba» funcionando ni un puerto ocupado después de una baja. Si estás en ventas, no apliques un descuento a mano sin fecha de fin, aunque el sistema te deje. Y si estás en mercadeo, antes de lanzar un plan o subir un precio, pregunta qué pasa con los clientes de los planes viejos y qué control va a comprobar, después del primer ciclo, que se cobró lo que se quería cobrar.

La idea con la que cierra este capítulo es la que define toda la disciplina: **las fugas viven entre sistemas, y se encuentran cruzando listas, no mirando una sola.**

### Pruébate

- **¿Qué diferencia hay entre una fuga de ingresos y un fraude?**
  Respuesta: La fuga es un error de proceso o de sistemas: un servicio entregado que no se cobra, o se cobra mal, sin que nadie lo haya querido. El fraude es intencional: alguien usa el servicio sabiendo que no lo pagará, o se lo carga a otro.
- **¿Por qué un cliente facturado sin servicio también es un problema, si el dinero entra?**
  Respuesta: Porque el cliente terminará descubriéndolo, reclamará la devolución y probablemente se irá; además, cobrar un servicio no entregado puede ser una infracción ante el regulador.
- **Una casa aparece en la red y en el BSS, pero no en la facturación. ¿Qué significa y quién lo corrige?**
  Respuesta: Es un contrato activo que no se factura, por ejemplo por una cuenta de facturación mal creada. Lo corrige facturación (o pedidos, si el problema nació en el alta); el equipo de aseguramiento de ingresos lo detecta y abre el caso.
- **¿Por qué la casa 231 aparece como dos alarmas si cruzas solo por número de serie?**
  Respuesta: Porque la ONT instalada tiene una serie y la orden se cargó con otra: el cruce ve una ONT sin contrato y un contrato sin ONT. Es un falso positivo por un error de dato; se evita normalizando las llaves y probando una segunda llave, como el puerto o la dirección.
- **¿Por qué el área que detecta una fuga no debería corregirla ella misma?**
  Respuesta: Porque así el área dueña del proceso se entera de que su proceso está roto y lo arregla en el origen; si el detector corrige en silencio, la fuga vuelve el mes siguiente.
- **La promoción de Carmen quedó sin fecha de fin. ¿Cuánto deja de cobrar el operador en su primer año?**
  Respuesta: US$13 por mes desde el cuarto mes, es decir, nueve meses: US$117.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un *join* en SQL y qué diferencia hay entre un *inner join*, un *left join* y un *full outer join* cuando se cruzan dos tablas?
   Pista: busca «tipos de JOIN en SQL con diagramas».
2. ¿Cómo autentica una OLT a una ONT GPON (por número de serie, por contraseña o por LOID) y qué tan fácil es clonar una?
   Pista: busca «GPON ONU authentication serial number password LOID».
3. ¿Qué es la ley Sarbanes-Oxley (SOX) y por qué obliga a muchas empresas a documentar y probar sus controles sobre los ingresos?
4. ¿Qué dice la norma contable NIIF 15 (IFRS 15) sobre cuándo se reconoce un ingreso, y qué cambia cuando la instalación se regala a cambio de una permanencia?
   Pista: busca «NIIF 15 telecomunicaciones obligaciones de desempeño».
5. ¿Qué es el modelo de las tres líneas del Instituto de Auditores Internos y dónde quedaría en él un equipo de aseguramiento de ingresos?
   Pista: busca «modelo de las tres líneas IIA 2020».

### Para saber más

- [BSS: del producto a la factura, capítulo 34 de Cómo funciona un telco](https://aaramirez.github.io/telco/34-bss.html) · lectura
- [Voz sobre IP, capítulo 22 de Cómo funciona un telco (el fraude telefónico)](https://aaramirez.github.io/telco/22-voz-sobre-ip.html) · lectura
- [Revenue assurance (Wikipedia, inglés)](https://en.wikipedia.org/wiki/Revenue_assurance) · lectura
- [TMF637 Product Inventory, la Open API de inventario de productos (GitHub de TM Forum, inglés)](https://github.com/tmforum-apis/TMF637_ProductInventory) · referencia
- [Motores antifraude, el curso de reglas y modelos de fraude](https://aaramirez.github.io/antifraude/temario.html) · curso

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

---

# Migrar el BSS sin dejar de facturar

*Cambiar el sistema que factura es como cambiar el motor de un avión en pleno vuelo: cien mil clientes siguen recibiendo su factura y pagando mientras tanto. Este capítulo sigue una migración de punta a punta: por qué se hace, cómo se elige la estrategia, cómo se mueven los datos, cómo se compara factura por factura y qué pasa el fin de semana del cambio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/bss/13-migrar-el-bss.html.

Imagina que Fibra Ejemplo decide cambiar su sistema de facturación y cobranza. Es la plataforma que compró cuando tenía cinco mil clientes y que lo acompañó hasta los cien mil. Ya no da más: cada promoción nueva necesita un desarrollo del proveedor, los reportes se arman a mano y el ciclo del 8 tarda toda la madrugada en correr.

El proyecto tiene una sola condición, y es durísima: **nadie tiene que notarlo**. El 8 de cada mes, Carmen tiene que recibir su factura con el mismo total que habría recibido con el sistema viejo, y el 1, Elena y Marcos, las suyas. Los pagos que entran por los agentes el fin de semana del cambio tienen que aplicarse. Los clientes suspendidos que pagan tienen que reconectarse. Y si algo sale mal, tiene que haber forma de volver atrás.

Este capítulo sigue esa migración imaginaria de punta a punta. Es el último del curso, y no es casualidad: para migrar un **BSS** (*Business Support Systems*, los sistemas del negocio) hay que entender todas las piezas anteriores, porque todas se mueven a la vez.

*Diagrama: **El camino de una migración.** Una línea de tiempo de izquierda a derecha con ocho etapas: decidir, limpiar los datos, construir y mapear, ensayar la migración, correr en paralelo, el fin de semana del cambio, el hipercuidado y apagar el sistema viejo. Debajo de cada etapa, cuánto suele durar en un operador mediano y qué capítulo de este curso se pone a prueba. Arriba, dos barras: el sistema viejo, que factura hasta el día del cambio y sigue encendido un tiempo más por si hay que volver; y el nuevo, que primero factura «en la sombra» y después de verdad. Las etapas que trata este capítulo están resaltadas.* ([ver el diagrama](https://aaramirez.github.io/bss/13-migrar-el-bss.html#13-diagrama-1))

## Por qué se migra y por qué tantos proyectos fracasan

Nadie migra un BSS por gusto. Es caro, largo y arriesgado, y el mejor resultado posible es que los clientes no se den cuenta. Las razones que empujan a hacerlo son pocas y se repiten:

- **El proveedor deja de dar soporte** (*end of support*, fin del soporte): la versión instalada ya no recibe correcciones ni parches de seguridad, y la nueva es, en la práctica, otro producto.
- **El negocio pide lo que el sistema no puede**: promociones más finas, paquetes convergentes, prepago y postpago en la misma cuenta, ventas a empresas. El capítulo 4 lo llamó **tiempo de lanzamiento** (*time to market*): si un plan nuevo tarda seis meses, el sistema está frenando al negocio.
- **El costo**: licencias que suben, servidores viejos, un equipo entero dedicado a mantener integraciones frágiles.
- **El crecimiento**: el ciclo ya no termina en la noche, la plataforma no escala o el operador compró a otro y ahora tiene dos BSS que hacer uno.

El problema es que las migraciones de BSS tienen fama de salir mal, y la fama es merecida: muchas se atrasan, cuestan bastante más de lo previsto o terminan con semanas de facturas erradas. Las causas también se repiten:

- **Los datos están peor de lo que todos creían.** Clientes duplicados, direcciones incompletas, cuentas sin titular, saldos que nadie sabe explicar. Se descubre tarde, cuando hay que cargarlos.
- **El alcance crece.** Cada área aprovecha el proyecto para pedir su mejora, y el sistema nuevo termina con tantas personalizaciones que se parece al viejo, pero más caro.
- **Se copia el sistema viejo en vez del negocio.** Se reproducen reglas que nadie entiende («siempre fue así»), incluidos los errores, en lugar de preguntar qué debería pasar.
- **Se prueba poco y tarde.** La primera vez que se ve una factura completa del sistema nuevo es semanas antes del cambio.
- **No hay paralelo ni vuelta atrás.** Se apaga el viejo un viernes y se cruza los dedos.
- **Se olvida a las personas.** Los agentes de atención, los analistas de cobranza y los cajeros aprenden el sistema nuevo el lunes del cambio, con los clientes en la línea.

Casi todo lo que sigue en este capítulo es una forma de atacar una de estas causas.

## Estrategias: todo de una vez, por segmentos o en convivencia

La primera decisión grande es **cómo** pasan los clientes del sistema viejo al nuevo. Hay tres estrategias, y cada una cambia el plazo, el costo y lo que pasa si algo sale mal. Valen para cualquier sistema, y el curso Arquitectura de sistemas de un telco las trata en general en su capítulo [«Cambiar un sistema sin apagar el operador»](https://aaramirez.github.io/arquitectura-de-sistemas-telco/19-migrar-sin-dejar-de-operar.html); aquí interesa lo que cambia cuando el sistema es el que factura.

> **Imagínalo así.** Piensa en mudar una biblioteca a un edificio nuevo. Puedes cerrar un fin de semana, llevar todos los libros de una vez y abrir el lunes en el edificio nuevo. Puedes mudarla por pisos: este mes los de historia, el próximo los de ciencia, con una parte en cada edificio mientras dura. O puedes abrir el edificio nuevo para los libros que van llegando, dejar los viejos donde están y mudarlos de a poco, a medida que alguien los pide.

**Todo de una vez** (*big bang*). Un fin de semana se migran todos los clientes, el lunes todo el operador trabaja en el sistema nuevo y el viejo queda apagado. Es la estrategia más corta y la más barata, porque nunca hay que mantener dos sistemas al mismo tiempo ni integrarlos entre sí. Su riesgo es el peor caso: si algo sale mal, sale mal para los cien mil clientes a la vez. Funciona bien en operadores chicos, con datos limpios y un ensayo completo que salió bien.

**Por segmentos u olas** (*phased migration*). Los clientes se pasan por grupos. En facturación hay un segmento natural: **el ciclo**. Fibra Ejemplo tiene cuatro ciclos de unos 25.000 clientes cada uno (días 1, 8, 15 y 22), así que puede migrar primero el ciclo del 22, mirar cómo salen sus facturas, corregir y seguir con el del 15, y así. Si algo falla, falla para un cuarto de los clientes, y lo que se aprende en la primera ola mejora las siguientes. El precio es que durante unos meses conviven los dos sistemas: los reportes de finanzas tienen que juntar los dos, la cobranza mira dos pantallas y las integraciones con la red, la pasarela y el **ERP** (*Enterprise Resource Planning*, el sistema de contabilidad y finanzas) tienen que saber a qué sistema preguntar por cada cliente.

**Convivencia** (*coexistence*). Los clientes nuevos y los que cambian de plan entran directamente al sistema nuevo; los demás se quedan en el viejo y migran de a poco, a veces ofreciéndoles un plan nuevo para que el cambio tenga sentido para ellos. En el software a este patrón se le dice de la **higuera estranguladora** (*strangler fig*): el sistema nuevo crece alrededor del viejo hasta que el viejo ya no hace nada y se apaga. La pieza que lo hace posible, una fachada que desvía cada flujo al sistema que corresponde, está explicada en ese capítulo 19 de Arquitectura, con su propio laboratorio. Es la estrategia de menor riesgo por cliente, pero la más larga y la más cara: los dos sistemas conviven durante uno o dos años, y los últimos clientes, los de planes viejos que nadie quiere tocar, suelen ser los más difíciles de mover.

*Diagrama: **Tres estrategias, mes a mes.** Tres filas, una por estrategia, con el mismo eje de tiempo en meses. En cada fila, una barra apilada muestra cuántos clientes factura cada sistema: en gris el viejo, en color tierra el nuevo. Todo de una vez: un solo salto, de gris a tierra, en un fin de semana. Por olas: cuatro escalones, uno por ciclo (22, 15, 8 y 1), con un mes entre cada uno. Convivencia: una rampa larga, porque los clientes nuevos entran al sistema nuevo y los viejos migran de a poco durante un año y medio. A la derecha de cada fila, el peor caso: cuántos clientes se ven afectados si la carga falla.* ([ver el diagrama](https://aaramirez.github.io/bss/13-migrar-el-bss.html#13-diagrama-2))

No hay una estrategia correcta en abstracto. Depende del tamaño del operador, de qué tan limpios estén sus datos y de cuánto riesgo está dispuesto a aceptar. Pruébalo.

> **Laboratorio interactivo: Elige la estrategia**
>
> Mueve el tamaño del operador, la calidad de sus datos y el riesgo que acepta la dirección, y elige una de las tres estrategias. Mira el plazo, el costo relativo y el peor caso de cada una, y la recomendación que sale de la combinación.
>
> Es un modelo de juguete con números de ejemplo: sirve para ver las tendencias, no para presupuestar un proyecto real.
>
> Se usa en la página: https://aaramirez.github.io/bss/13-migrar-el-bss.html#13-lab-1

## Migrar datos: limpiar, mapear y conciliar

La parte más larga de una migración no es instalar el sistema nuevo: es mover los datos. Un BSS de cien mil clientes tiene, además de los clientes, sus cuentas, sus productos contratados, las promociones en curso con su fecha de fin, las permanencias con los meses que faltan, los saldos abiertos, los pagos sin aplicar, los acuerdos de pago, el historial de facturas y los medios de pago. Todo eso tiene que llegar al sistema nuevo **completo, correcto y cuadrado**.

El trabajo se ordena en un proceso que la industria llama **ETL** (*Extract, Transform, Load*, extraer, transformar y cargar), con un paso previo y uno posterior que son los que más importan. El método general, con la tabla que une cada identificador viejo con el nuevo, está en el mismo capítulo 19 de Arquitectura; aquí van los pasos con lo que tienen de propio en la facturación.

**Perfilar** (*data profiling*). Antes de mover nada, se mira qué hay. ¿Cuántos clientes no tienen documento? ¿Cuántas cuentas no tienen titular? ¿Cuántos valores distintos tiene el campo «estado»? Suelen aparecer sorpresas: estados que nadie recuerda qué significan, fechas del año 1900, clientes con saldo negativo. El perfilado se hace meses antes del cambio, porque cada sorpresa es trabajo.

**Limpiar** (*data cleansing*). Lo que se puede corregir se corrige **en el sistema viejo**, antes de migrar: fusionar los clientes duplicados (el capítulo 3 mostró cómo), completar direcciones, cerrar cuentas sin servicios. Limpiar en el origen tiene una ventaja: lo limpio se ve en las facturas del viejo, y el paralelo compara datos iguales.

**Mapear** (*data mapping*). Es el diccionario entre los dos sistemas, campo por campo y valor por valor. El viejo guarda el estado del cliente como una letra (`A`, `S`, `B`); el nuevo, como palabras (`active`, `suspended`, `terminated`). El viejo guarda la promoción como «25 % hasta el mes 3»; el nuevo, como un descuento con fecha de fin. El mapeo se escribe en una tabla que firman las áreas de negocio, no solo sistemas, porque detrás de cada fila hay una decisión: ¿qué pasa con el cliente que está a mitad de su promoción? Tiene que llegar al sistema nuevo con los meses que le quedan, ni uno más ni uno menos; si no, el operador regala descuentos o rompe una promesa. Lo mismo con la permanencia: el cliente que lleva cinco de sus doce meses tiene que llegar con siete por cumplir.

**Cargar** (*load*). Los datos transformados entran al sistema nuevo, normalmente por sus propias **APIs** (*Application Programming Interfaces*, interfaces de programación) o por cargadores masivos. Lo que no pasa las validaciones del nuevo (un documento con formato inválido, un producto que ya no existe en el catálogo) no se fuerza: va a una **cuarentena** (*quarantine*) con el motivo, para corregirlo y volver a cargar.

**Conciliar** (*reconciliation*). Es el paso que distingue una migración seria de una apuesta. Después de cargar, se comparan los dos sistemas con **totales de control** (*control totals*): ¿cuántos clientes activos, suspendidos y dados de baja hay en cada uno?, ¿cuánto suma la deuda total?, ¿y la deuda por tramo de antigüedad (30, 60 y 90 días, como en el capítulo 10)?, ¿cuántas promociones en curso?, ¿cuántos medios de pago? Si un número no cuadra, se busca la diferencia cliente por cliente hasta explicarla. Una diferencia sin explicar es un cliente al que le va a llegar una factura equivocada.

*Diagrama: **El viaje de los datos, del sistema viejo al nuevo.** De izquierda a derecha: el sistema viejo, la extracción, el área de preparación donde se transforman los datos con la tabla de mapeo, la carga y el sistema nuevo. ① Se extraen los datos y ② se perfilan; ③ lo que está mal se corrige en el origen, en el sistema viejo, con una flecha que vuelve. ④ Se transforman con el mapeo y ⑤ se cargan; ⑥ lo que el sistema nuevo rechaza va a la cuarentena y vuelve corregido. ⑦ Al final, la conciliación compara los totales de control de los dos lados: si cuadran, luz verde; si no, se busca la diferencia.* ([ver el diagrama](https://aaramirez.github.io/bss/13-migrar-el-bss.html#13-diagrama-3))

Los medios de pago merecen una línea aparte. Como vimos en el capítulo 12, el BSS no guarda el número de la tarjeta de Carmen, sino un token de la pasarela. Si la pasarela no cambia, el token se migra como un dato más. Si cambia también la pasarela, el token viejo no sirve en la nueva, y hay que pedirles a las dos pasarelas que trasladen las tarjetas entre ellas, con sus propios controles de seguridad, o pedirles a los clientes que vuelvan a registrar su tarjeta. Por eso conviene no cambiar la pasarela en el mismo proyecto.

Y una regla que se rompe con frecuencia: los datos reales de los clientes no se copian a los ambientes de prueba tal como están. Se **enmascaran** (*data masking*), reemplazando nombres, documentos y teléfonos por valores ficticios, salvo en el ambiente controlado donde se ensaya la migración final.

Una migración se ensaya varias veces antes de la de verdad. Cada **ensayo** (*mock migration*, migración de prueba) carga todos los datos en un ambiente de prueba, mide cuánto tarda, concilia y deja una lista de errores para corregir. Lo habitual es hacer tres o más ensayos, hasta que uno sale limpio y en el tiempo que da el fin de semana del cambio.

### Práctica (en la terminal): Concilia una carga con totales de control

Vas a correr un programa corto de Python que compara la extracción del sistema viejo con lo que quedó cargado en el nuevo, primero con totales y después cliente por cliente. Los datos son ficticios y van dentro del programa. El sistema nuevo numera sus clientes desde el 61001 y guarda en `id_viejo` el número del viejo: es la **tabla de equivalencias** (*crosswalk*) que permite comparar uno con otro. Necesitas Python 3, que puedes bajar de [python.org](https://www.python.org/downloads/). Guarda este texto en un archivo llamado `conciliar.py`:

```
import csv, io

viejo = """cliente,estado,saldo
48214,A,0.00
48211,A,0.00
48037,S,45.00
48052,A,45.00
49018,A,33.75
49027,B,0.00
49035,A,12.40
"""
nuevo = """cliente,id_viejo,estado,saldo
61001,48214,active,0.00
61002,48211,active,0.00
61003,48037,suspended,45.00
61004,48052,active,45.00
61005,49018,active,33.75
61006,49035,active,1240
"""
MAPEO = {"A": "active", "S": "suspended", "B": "terminated"}

def leer(texto, clave):
    return {f[clave]: f for f in csv.DictReader(io.StringIO(texto))}

v, n = leer(viejo, "cliente"), leer(nuevo, "id_viejo")

print("TOTALES DE CONTROL")
for estado in MAPEO.values():
    cv = sum(1 for f in v.values() if MAPEO[f["estado"]] == estado)
    cn = sum(1 for f in n.values() if f["estado"] == estado)
    print(f"  {estado:<11} viejo {cv}  nuevo {cn}  {'ok' if cv == cn else 'NO CUADRA'}")
sv = sum(float(f["saldo"]) for f in v.values())
sn = sum(float(f["saldo"]) for f in n.values())
print(f"  deuda total viejo {sv:.2f}  nuevo {sn:.2f}  diferencia {sn - sv:.2f}")

print("CLIENTE POR CLIENTE")
for c, f in v.items():
    if c not in n:
        print(f"  {c}: no se cargó (estado {f['estado']})")
    elif MAPEO[f["estado"]] != n[c]["estado"]:
        print(f"  {c}: estado {f['estado']} se cargó como {n[c]['estado']}")
    elif abs(float(f["saldo"]) - float(n[c]["saldo"])) > 0.005:
        print(f"  {c} (nuevo {n[c]['cliente']}): saldo {f['saldo']} se cargó como {n[c]['saldo']}")
```

```
# Windows
python conciliar.py

# macOS y Linux
python3 conciliar.py
```

1. Mira primero solo los totales: ¿qué estados cuadran y cuáles no?, ¿cuánto vale la diferencia de deuda?
2. Después mira la lista cliente por cliente y explica cada diferencia.
3. Corrige el saldo del cliente `61006` en el texto de `nuevo` (escribe `12.40`) y vuelve a correrlo.

**Qué observar:** los totales avisan que algo anda mal antes de mirar cliente por cliente: hay un cliente dado de baja de menos y la deuda del sistema nuevo es US$1.227,60 más alta. La lista lo explica. El `49027` no se cargó: si la regla de la migración era «las bajas no se migran», es una diferencia esperada y se anota; si no, es un error. El `49035` tenía US$12,40 y quedó con US$1.240: el separador decimal se perdió en la transformación, el error clásico de mover números entre sistemas con distinta configuración regional. Con siete clientes lo ves a ojo; con cien mil, solo los totales de control te avisan que hay que buscar.

## Facturación en paralelo y comparación factura por factura

Los ensayos prueban que los datos llegan. El **paralelo** (*parallel run*, también *shadow billing*, facturación en la sombra) prueba algo más difícil: que el sistema nuevo **factura igual que el viejo**. Durante uno o más ciclos, los dos sistemas corren el mismo ciclo con los mismos datos. Las facturas del viejo se emiten de verdad; las del nuevo se generan, pero no salen a ningún cliente. Después se comparan, factura por factura y línea por línea.

Para que la comparación sirva, las dos corridas tienen que recibir **exactamente lo mismo**: los mismos clientes, los mismos registros de uso de la mediación, los mismos pagos y los mismos ajustes, tomados hasta la misma hora. Si al nuevo le faltan los registros de llamadas de la última hora, cada diferencia de voz va a parecer un error del sistema, cuando es un error de la prueba.

Cada diferencia se clasifica en una de tres clases:

- **Error** del sistema nuevo: un cargo duplicado, una promoción que no se migró, un consumo que no llegó. Se corrige y se vuelve a correr el paralelo.
- **Mejora**: el sistema nuevo tiene razón y el viejo estaba mal. Es más común de lo que parece: el descuento que debió vencer hace meses y el viejo sigue aplicando (la fuga del capítulo 11), o un precio que bajó en el catálogo y el viejo no tomó. Una mejora también es un cambio para el cliente, así que se decide qué hacer con ella antes del cambio: avisar, compensar o devolver lo cobrado de más.
- **Redondeo**: diferencias de un centavo en el impuesto que la factura desglosa, porque el sistema viejo lo calcula línea por línea y el nuevo sobre el total, la decisión de redondeo del capítulo 7. Como los precios de Fibra Ejemplo incluyen el impuesto, el total que paga el cliente no cambia; cambia el impuesto que se declara. Se acepta dentro de una **tolerancia** (*tolerance*) fijada antes, por ejemplo dos centavos por factura, y se documenta.

El objetivo no es cero diferencias, sino **cero diferencias sin explicar**. Un criterio habitual para dar luz verde es que, en uno o dos ciclos completos, todas las facturas sean idénticas o tengan una diferencia clasificada como mejora o redondeo, y que no quede ningún error abierto. Fíjate en un detalle del laboratorio: dos facturas pueden tener exactamente la misma diferencia y merecer veredictos opuestos.

> **Laboratorio interactivo: Paralelo**
>
> Mira las facturas del mismo mes calculadas por el sistema viejo y por el nuevo, con los clientes identificados por su número del sistema viejo. Abre el detalle de cada una que no coincide, compara sus líneas y clasifica la diferencia como error, mejora o redondeo. Al final, decide si el sistema nuevo está listo para facturar de verdad.
>
> Clientes con su número del sistema viejo. Montos en dólares; los precios ya incluyen el impuesto de ejemplo del 15 %, y la factura lo desglosa: el sistema viejo lo calcula línea por línea; el nuevo, sobre el total, la regla que se eligió para el futuro. Tolerancia de redondeo: dos centavos por factura.
>
> Se usa en la página: https://aaramirez.github.io/bss/13-migrar-el-bss.html#13-lab-2

## El fin de semana del cambio y el plan de vuelta atrás

Llega el día. El paso del viejo al nuevo se llama **cambio** o paso a producción (*cutover*), y en facturación se elige con calendario: justo después de que corre un ciclo, para tener el mayor margen posible antes del siguiente. En Fibra Ejemplo, con ciclos los días 1, 8, 15 y 22, la mejor ventana es el fin de semana que sigue al ciclo del 22: entre el lunes del cambio y el ciclo del 1 quedan unos seis días para corregir lo que aparezca.

El fin de semana se escribe hora por hora en un **plan del cambio** (*cutover plan*), con un responsable para cada paso y criterios claros para seguir o parar. Una versión resumida:

| Cuándo | Qué pasa |
|---|---|
| Viernes 22, madrugada | Corre el ciclo del 22 en el sistema viejo, el último que factura. |
| Viernes 18:00 | **Congelamiento** (*freeze*): el viejo deja de aceptar cambios. Los pedidos nuevos se guardan en una cola; los pagos se siguen recibiendo y se guardan para aplicar después. |
| Viernes 20:00 | Extracción final: los datos del viejo, con todo lo que cambió desde el último ensayo. |
| Sábado, madrugada a mediodía | Transformación y carga en el nuevo. |
| Sábado 16:00 | Conciliación con totales de control. **Primer punto de decisión**: si no cuadra, se para. |
| Sábado noche a domingo mañana | **Pruebas de humo** (*smoke tests*): pruebas cortas de lo esencial con clientes de prueba: crear un pedido, aplicar un pago, suspender y reconectar, emitir una factura de muestra del ciclo del 1. |
| Domingo 12:00 | **Punto de no retorno** (*point of no return*): la última decisión de seguir o volver. |
| Domingo tarde | Se aplican los pagos del fin de semana y se procesan los pedidos en cola. Se abren los canales digitales. |
| Lunes 8:00 | Abren las tiendas y el centro de atención con el sistema nuevo. |

*Diagrama: **El fin de semana del cambio, hora por hora.** Una línea de tiempo del viernes a la mañana al lunes a las 8:00, con dos carriles: arriba el sistema viejo, abajo el nuevo. El viejo factura el ciclo del 22, se congela el viernes a las 18:00 y queda en espera, intacto. El nuevo recibe la extracción, la carga y las pruebas. Dos rombos marcan los puntos de decisión: la conciliación del sábado a las 16:00 y el punto de no retorno del domingo a las 12:00. Antes de cada rombo, una flecha punteada de vuelta atrás lleva de nuevo al viejo. Después del punto de no retorno, la única salida es corregir hacia adelante. Debajo, una franja con los pagos de los agentes que se guardan en cola y se aplican el domingo.* ([ver el diagrama](https://aaramirez.github.io/bss/13-migrar-el-bss.html#13-diagrama-4))

El **plan de vuelta atrás** (*rollback plan*) es lo que hace posible dormir esa semana. Su idea central es simple: el sistema viejo **no se toca**. Se congela, pero no se borra ni se modifica, y todas sus integraciones quedan listas para reactivarse. Si en cualquier punto de decisión algo no cuadra, se reabre el viejo, se reaplican los pagos y pedidos que entraron durante el fin de semana, y el lunes el operador trabaja como si nada. La migración se reprograma.

Después del punto de no retorno ya no se vuelve: el sistema nuevo empezó a recibir pagos, pedidos y cambios que el viejo no tiene, y volver significaría perderlos. Desde ahí, cualquier problema se resuelve **corrigiendo hacia adelante** (*fix forward*). Por eso el punto de no retorno se pone lo más tarde posible, después de las pruebas de humo, y se decide con datos, no con cansancio.

Hay un detalle que separa los planes buenos de los malos: **los clientes no se detienen el fin de semana**. Un cliente suspendido que paga en un agente el sábado a la tarde no puede esperar al lunes para tener Internet. El plan tiene que decir quién lo reconecta, con qué lista y por qué medio, mientras los dos sistemas están congelados. Lo mismo con un cliente que llama para dar de baja su servicio o reportar una falla: el centro de atención necesita un procedimiento de contingencia escrito, no improvisado.

## Indicadores de éxito: reclamos, facturas corregidas y recaudación

El lunes no termina la migración. Empieza el **hipercuidado** (*hypercare*): un período, normalmente de dos o tres ciclos completos de facturación, en que el equipo del proyecto sigue a tiempo completo, se revisan los indicadores todos los días y cada incidente se atiende con prioridad. En Fibra Ejemplo, el hipercuidado dura hasta que cada uno de los cuatro ciclos haya corrido al menos dos veces en el sistema nuevo.

Los indicadores se eligen **antes** del cambio, con su valor de referencia del sistema viejo, para poder decir «estamos igual o mejor» con números y no con impresiones:

| Indicador | Qué mide | Qué se espera |
|---|---|---|
| Reclamos de facturación por cada mil facturas | Si los clientes entienden y aceptan sus facturas | No subir respecto del viejo; una subida pequeña el primer ciclo se tolera si baja en el segundo |
| Facturas corregidas (notas de crédito) | Cuántas facturas salieron mal y hubo que corregir | Cerca de cero por errores del sistema nuevo |
| Recaudación a tiempo | Qué porcentaje de lo facturado se cobra antes del vencimiento | Igual que antes; si cae, puede ser una factura confusa o un débito automático que no se migró bien |
| Pagos sin aplicar | Pagos recibidos que no encontraron su factura (capítulo 9) | Que la bandeja no crezca |
| Llamadas al centro de atención | El primer termómetro de que algo raro pasó | Una subida en los días de emisión, que vuelve a lo normal |
| Duración del ciclo | Cuántas horas tarda en correr un ciclo | Igual o menos; era una de las razones del cambio |
| Pedidos trabados | Pedidos que no avanzan entre el BSS y el **OSS** (*Operations Support Systems*, los sistemas que operan la red; capítulo 5) | Sin aumento después del cambio |

La recaudación merece atención especial porque tarda en mostrarse: si un grupo de clientes con débito automático perdió su medio de pago en la migración, el problema no aparece el día del cambio sino quince días después, cuando vencen sus facturas y nadie les cobra. Por eso se mira por cohorte: los clientes con débito automático, los que pagan en agentes, los que pagan por la app.

Recién cuando el hipercuidado termina con los indicadores en su sitio, el sistema viejo se apaga para siempre. Antes se exporta y se archiva lo que hay que guardar por ley, como el historial de facturas de los años en que la autoridad tributaria puede pedirlo, en un formato que se pueda consultar sin el sistema viejo.

> **Un caso real.** Un operador FTTH de la región migró su facturación con la estrategia por ciclos. El primer paralelo mostró miles de diferencias, y el equipo estuvo a punto de declarar que el sistema nuevo no servía. Al clasificarlas, la gran mayoría eran de una sola causa: el viejo calculaba el impuesto incluido línea por línea y el nuevo sobre el total, con diferencias de un centavo en el impuesto desglosado. Se tomó la decisión de qué regla usar, se fijó la tolerancia y la lista se redujo a unas decenas, entre ellas un grupo de clientes con un descuento de bienvenida que el sistema viejo nunca había dejado de aplicar. El operador decidió respetarlo hasta fin de año y avisarles antes de retirarlo, en vez de que el cambio de sistema se notara como una subida de precio. La primera ola salió con menos reclamos que un ciclo normal.

> **En la práctica.** Si te toca participar en una migración desde cualquier área, tu aporte más valioso es conocer los casos raros: el cliente con un acuerdo especial, la promoción que se vendió solo en una tienda, el ajuste que se hace a mano todos los meses. Esos casos no están en ningún documento y son los que rompen el paralelo. Escríbelos y llévalos a la mesa del mapeo. Y si estás en atención o cobranza, pide ver facturas del sistema nuevo antes del cambio: vas a ser quien las explique.

La migración de Fibra Ejemplo termina como debe terminar: el 8 del mes siguiente al cambio, Carmen recibe su factura, la mira diez segundos y la paga. No sabe que salió de otro sistema. Lo que te llevas de este capítulo: **una migración se gana en los datos y en el paralelo, no en el día del cambio.**

### Pruébate

- **¿Qué ventaja tiene migrar por ciclos de facturación en un operador como Fibra Ejemplo?**
  Respuesta: Si algo falla, afecta solo a los clientes de un ciclo (unos 25.000 de 100.000), y lo que se aprende en la primera ola mejora las siguientes. El costo es mantener los dos sistemas conviviendo unos meses.
- **¿Por qué conviene limpiar los datos en el sistema viejo y no durante la transformación?**
  Respuesta: Porque lo corregido se ve en las facturas del viejo, el paralelo compara datos iguales y la limpieza no depende de una regla escondida en el proceso de migración.
- **Una clienta está en el segundo de los tres meses de su promoción el día del cambio. ¿Qué debe pasar con ella?**
  Respuesta: Tiene que llegar al sistema nuevo con el descuento y la fecha de fin correctos: le queda un mes de promoción, ni uno más ni uno menos.
- **¿Qué es un total de control y para qué sirve?**
  Respuesta: Un número que resume un conjunto de datos (cuántos clientes por estado, cuánto suma la deuda) y se calcula en los dos sistemas. Si no cuadra, avisa que hay diferencias antes de revisar cliente por cliente.
- **En el paralelo, el sistema nuevo cobra US$10 más que el viejo a un cliente. ¿Es un error?**
  Respuesta: Depende. Si el nuevo perdió una promoción vigente, es un error. Si el viejo seguía aplicando un descuento vencido, es una mejora. La diferencia sola no decide: hay que mirar las líneas.
- **¿Qué cambia después del punto de no retorno?**
  Respuesta: El sistema nuevo ya recibió pagos, pedidos y cambios que el viejo no tiene. Volver significaría perderlos, así que los problemas se corrigen hacia adelante.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la configuración regional (*locale*) de un sistema y por qué cambia cómo se escriben los decimales y las fechas?
   Pista: busca «locale separador decimal coma punto».
2. ¿Qué diferencia hay entre un ETL y un ELT, y por qué las plataformas de datos en la nube prefieren el segundo?
   Pista: busca «ETL vs ELT».
3. ¿Qué es la captura de datos de cambios (*Change Data Capture*, CDC) y cómo permite extraer solo lo que cambió desde la última extracción?
   Pista: busca «change data capture».
4. ¿Cuántos años exige la autoridad tributaria de tu país que se guarden las facturas emitidas?
   Pista: busca en el sitio de la autoridad tributaria «plazo de conservación de comprobantes».
5. ¿Qué es una prueba de carga y cómo se estima si un sistema podrá correr un ciclo de 25.000 facturas en una noche?
   Pista: busca «prueba de carga rendimiento batch».

### Para saber más

- [BSS: del producto a la factura, capítulo 34 de Cómo funciona un telco](https://aaramirez.github.io/telco/34-bss.html) · lectura
- [Strangler Fig Application, de Martin Fowler (inglés)](https://martinfowler.com/bliki/StranglerFigApplication.html) · lectura
- [Arquitectura de sistemas de un telco (curso)](https://aaramirez.github.io/arquitectura-de-sistemas-telco/temario.html) · curso
- [Sistemas ERP (curso)](https://aaramirez.github.io/sistemas-erp/temario.html) · curso
