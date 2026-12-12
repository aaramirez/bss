---
titulo: "Tabla de contenido"
curso: "BSS: los sistemas del negocio del operador"
url: https://aaramirez.github.io/bss/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
