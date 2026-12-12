---
titulo: "Aseguramiento de ingresos y fraude: las fugas del negocio"
curso: "BSS: los sistemas del negocio del operador"
posicion: "Capítulo 11 de 13"
url: https://aaramirez.github.io/bss/11-aseguramiento-de-ingresos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
