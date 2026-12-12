---
titulo: "Mediación y tarificación: contar lo que se usó y ponerle precio"
curso: "BSS: los sistemas del negocio del operador"
posicion: "Capítulo 06 de 13"
url: https://aaramirez.github.io/bss/06-mediacion-y-tarificacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
