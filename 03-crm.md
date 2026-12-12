---
titulo: "El CRM: la ficha única del cliente"
curso: "BSS: los sistemas del negocio del operador"
posicion: "Capítulo 03 de 13"
url: https://aaramirez.github.io/bss/03-crm.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
