---
titulo: "Migrar el BSS sin dejar de facturar"
curso: "BSS: los sistemas del negocio del operador"
posicion: "Capítulo 13 de 13"
url: https://aaramirez.github.io/bss/13-migrar-el-bss.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
