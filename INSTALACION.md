# Instalación — Budget (Google Apps Script)

App de presupuesto por sobres estilo YNAB, corriendo sobre Google Sheets. Sin servidor, sin
base de datos, sin costo. Los datos viven en tu Drive y podés abrirlos como hoja de cálculo
cuando quieras.

**Cada persona instala su propia copia.** Todo queda dentro de tu cuenta de Google: tu
Spreadsheet, tu script, tu app. Nadie más ve tus números, ni siquiera quien te pasó estos
archivos. Si otra persona quiere usar la app, sigue esta misma guía con su cuenta.

---

## Qué vas a necesitar

- Una cuenta de Google (Gmail sirve).
- Una computadora para la instalación (el celular sirve después, para usarla).
- Los cuatro archivos de este repositorio:

  | Archivo del repo | Cómo se llama dentro de Apps Script | Tipo |
  |---|---|---|
  | `Codigo.gs` | `Codigo` | Script |
  | `Index.html` | `Index` | HTML |
  | `Estilos.html` | `Estilos` | HTML |
  | `Script.html` | `Script` | HTML |

- Unos **15 minutos**.

No hace falta saber programar: vas a copiar y pegar texto y tocar algunos menús.

---

## 1. Crear el Spreadsheet

1. Andá a [sheets.new](https://sheets.new) (abre una hoja nueva en tu Drive) y ponele un nombre,
   por ejemplo `Budget`.
2. **Archivo › Configuración** › pestaña *General* › **Zona horaria**: elegí la tuya y guardá.
   La app usa esta zona para saber qué día es hoy; con una zona equivocada, un gasto de hoy
   puede aparecer como "programado" o en el mes que no corresponde.

## 2. Pegar los cuatro archivos

1. En el Spreadsheet: **Extensiones › Apps Script**. Se abre el editor en otra pestaña, con un
   archivo `Código.gs` que trae unas líneas de ejemplo.
2. Arriba a la izquierda, donde dice *Proyecto sin título*, ponele `Budget`.
3. Abrí `Codigo.gs` de este repo, copiá **todo** su contenido, y en el editor borrá lo que
   había en `Código.gs` y pegalo ahí.
4. Botón **+** junto a *Archivos* › **HTML** › escribí `Index` (sin `.html`, Apps Script lo
   agrega solo) › Enter. Borrá el contenido de ejemplo y pegá el de `Index.html`.
5. Repetí el punto 4 para `Estilos` (con `Estilos.html`) y `Script` (con `Script.html`).
6. **Guardar** (Ctrl+S o el ícono de disquete).

Los nombres tienen que ser **exactos** (`Index`, `Estilos`, `Script`, con mayúscula inicial):
la app los busca por nombre y, si alguno no coincide, carga en blanco.

## 3. Crear las hojas

1. Volvé a la pestaña del Spreadsheet y **recargá la página** (F5). Después de unos segundos
   aparece un menú nuevo a la derecha de *Ayuda*: **Budget**.
2. **Budget › Setup sheets**.
3. La primera vez Google pide autorización, y muestra una advertencia que asusta pero es normal
   para un script propio que no pasó por la verificación de Google:
   1. *Revisar permisos* › elegí tu cuenta.
   2. Aparece *"Google no verificó esta app"*: tocá **Configuración avanzada** (o *Avanzado*).
   3. **Ir a Budget (no seguro)** › **Permitir**.

   El script solo lee y escribe en este Spreadsheet. El "no seguro" significa "no verificado
   por Google", y quien lo verifica en este caso sos vos: el código es el que acabás de pegar.
4. Si después de autorizar no pasó nada, corré **Budget › Setup sheets** de nuevo.

Aparecen 7 hojas abajo: `Accounts`, `Categories`, `Budgets`, `Transactions`, `Snapshots`,
`Recurring` y `Config`. **No les cambies el nombre ni las columnas**: son la base de datos.

La hoja `Categories` ya trae **20 categorías de ejemplo**, las típicas de YNAB, para que no
arranques de una página vacía:

| Grupo | Categorías |
|---|---|
| Gastos fijos | Arriendo / Hipoteca, Luz, Agua, Gas, Internet, Celular |
| Del día a día | Supermercado, Comer afuera, Transporte, Salud y farmacia |
| Gastos no mensuales | Mantenimiento del hogar, Mantenimiento del auto, Seguros, Regalos, Ropa |
| Metas | Fondo de emergencia, Vacaciones |
| Gustos | Entretenimiento, Suscripciones, Gastos personales |

Son un punto de partida: en el paso 8 las ajustás a tu vida.

## 4. Elegir tu moneda

En la hoja `Config`, la fila `currency` dice `$`. Cambiala por el símbolo que uses (`S/`, `€`,
`Bs`, `$`…). Es solo lo que se muestra delante de cada monto; la app maneja una única moneda.

## 5. Publicar la app

1. En el editor de Apps Script: botón azul **Implementar › Nueva implementación**.
2. Ícono de engranaje junto a *Seleccionar tipo* › **Aplicación web**.
3. Completá:
   - *Descripción*: lo que quieras, por ejemplo `v1`.
   - *Ejecutar como*: **Yo**.
   - *Quién tiene acceso*: **Solo yo**.
4. **Implementar**. Si vuelve a pedir autorización, repetí lo del paso 3.
5. Copiá la **URL de la aplicación web** (termina en `/exec`) y abrila. Esa es tu app.

> **No elijas "Cualquier persona" para compartirla.** Con *Ejecutar como: Yo*, cualquiera que
> abra tu URL estaría leyendo y escribiendo **tu** presupuesto. Si alguien más quiere usarla,
> que haga su propia instalación con esta guía.

## 6. Activar los movimientos programados

**Budget › Install daily trigger** (en el Spreadsheet). Una vez por día, de madrugada, la app
registra sola los ingresos, gastos o transferencias que hayas marcado como repetitivos (paso 8).
Si te pide autorización de nuevo, es porque ahora necesita poder correr sola: aceptá.

## 7. Instalar en el celular

Abrí la URL del paso 5 en el celular (con la misma cuenta de Google con la que instalaste) y:

- **iPhone (Safari)**: Compartir › *Añadir a pantalla de inicio*.
- **Android (Chrome)**: menú ⋮ › *Añadir a pantalla de inicio*.

Queda con ícono propio y sin barra de navegador.

## 8. Primeros pasos en la app

La app arranca con categorías pero sin cuentas ni dinero. Estos cuatro pasos la dejan lista
para el día a día. La interfaz está en inglés; abajo hay cinco pestañas: *Home*, *Plan*,
*Spending*, *Accounts* y *Reflect*.

### 8.1 Crear tus cuentas

Pestaña **Accounts** › **⊕**. Por cada lugar donde tengas plata o deuda:

| Tipo en la app | Qué es | Ejemplos | Qué poner en *Balance today* |
|---|---|---|---|
| **Cash or bank** | dinero que tenés y vas a gastar | efectivo, cuenta corriente, cuenta sueldo, billetera digital | el saldo de hoy |
| **Credit card** | dinero que debés | cada tarjeta de crédito | lo que debés hoy, en positivo |
| **Tracking** | patrimonio que no presupuestás | inversiones, AFP/fondo de pensión, auto, depósito a plazo | el valor de hoy |

Qué pasa con cada una:

- El saldo de una cuenta **Cash or bank** se suma a **Ready to Assign**: plata que todavía no
  tiene trabajo asignado.
- Una **Credit card** crea sola su categoría en el grupo *Credit Card Payments* (no hace falta
  crearla a mano). Ahí se va juntando la plata para pagar la tarjeta.
- Una cuenta **Tracking** suma al patrimonio y nada más: no toca el presupuesto.

Mejor crear todas las cuentas el mismo día, con el saldo de ese día: a partir de ahí, la app
lleva la cuenta.

### 8.2 Ajustar las categorías

Pestaña **Plan**. Las categorías de ejemplo se ajustan así:

- **Agregar** una categoría o un grupo nuevo: ícono del lápiz arriba (*Add category*), o menú
  ⋮ › *Add category*. En *Group* elegí uno existente o *New group…*.
- **Ocultar** o **borrar** una que no usás: tocá su nombre › *Hide category* o *Delete*. Ocultar
  es reversible (el ícono del filtro, *Show dormant categories*, muestra las ocultas y desde ahí
  *Bring it back*); borrar solo se puede mientras no tenga movimientos.
- **Renombrar**: la app no tiene esa opción. Cambiá el texto directamente en la hoja
  `Categories` del Spreadsheet (columna `name` o `groupName`), o borrá la de ejemplo y creá la
  tuya.

### 8.3 Repartir *Ready to Assign*

Arriba de Plan aparece un banner verde con lo que tenés sin asignar. En cada categoría, tocá el
monto de la columna *Assigned* y escribí cuánto le das para este mes. Cuando el banner
desaparece, cada peso tiene un trabajo. Ese es el método: **solo se gasta lo que ya está en un
sobre**.

Si asignaste de más, el banner se pone rojo; tocalo para sacar la diferencia de algún sobre.

### 8.4 Registrar movimientos

- **Un gasto**: botón **+ Transaction** › *Spending* › monto, cuenta, categoría, fecha.
- **Tu sueldo**: **+ Transaction** › *Income*. Va a *Ready to Assign*, salvo que
  ahí mismo le asignes categorías. Si se repite todos los meses, activá *Repeat this every
  month* y elegí el día: desde ahí se registra solo (paso 6).
- **Pagar la tarjeta**: **+ Transaction** › *Transfer*, de tu cuenta de banco hacia la tarjeta.

Si un ingreso programado llega antes de su día, tocá **Post now** en la sección *Scheduled* de
Spending: se registra con fecha de hoy y no se vuelve a postear cuando llegue el día.

Tocando un programado que viene de una regla se abre **Edit schedule**: ahí ves cómo se reparte
entre sobres y podés cambiarlo (subirle a uno, bajarle a otro, agregar o quitar líneas), además del
día del mes, la cuenta y el memo. El cambio vale para esa ocurrencia y todas las siguientes.
*Stop repeating* borra la regla (lo ya posteado queda).

---

## Usar la app

La interfaz imita la app móvil de YNAB. El botón **+ Transaction** (en Home, Plan y Spending)
abre el formulario de movimientos.

| Pestaña | Qué muestra |
|---|---|
| **Home** | Tarjeta **Pinned** con tus sobres favoritos y una tarjeta plegable con el resumen del mes (ingreso, asignado, gastado). |
| **Plan** | Los sobres por grupo, con columnas *Assigned* (editable tocando el monto) y *Available*. Tocá el nombre del mes para cambiarlo. Íconos: mostrar categorías ocultas, agregar categoría y menú ⋮ (elegir mes, etc.). |
| **Spending** | Movimientos del mes por fecha, con sección *Scheduled* para los programados (en el mes en curso, lo que viene hasta fin del mes siguiente, cada uno con **Post now** para registrarlo hoy). La lupa abre búsqueda y filtro por cuenta; ⋮ cambia de mes. |
| **Accounts** | Cuentas agrupadas en Cash, Credit y Tracking, más el patrimonio. ⊕ agrega una cuenta; tocando una cuenta podés corregir su saldo (*Adjust balance*), archivarla o borrarla. |
| **Reflect** | Desglose de gasto del mes; indicadores del mes (gastado, % de los sobres usados, ingreso recibido, deuda de tarjetas); *Where it went* con cada categoría: gastado de lo disponible, % y barra; *Average by category*: tus categorías ordenadas por gasto promedio mensual (de los últimos 3, 6 o 12 meses cerrados; el mes en curso no entra) con una mini-barra por mes, y tocando una ves su evolución mes a mes; ingreso vs. gasto de los últimos seis meses; efectivo y patrimonio. |

**Sobres fijados (Pinned):** en Home tocá **Edit**, marcá los sobres que querés ver y
**Save**. Se guardan en la hoja `Config` (clave `pinnedCategories`), así que se ven igual en
todos tus dispositivos. Al instalar por primera vez la tarjeta arranca vacía.

**Apariencia (diez temas):** en **Home**, el ícono ◐ de la esquina superior derecha abre
*Apariencia* con diez diseños, agrupados en oscuros y claros:

| Tema | Tipo | Cómo se ve |
|---|---|---|
| **Medianoche** | Oscuro | El original: azul marino oscuro, pastillas de color sobre filas casi negras. |
| **Bosque** | Oscuro | Cálido: verdes profundos con acentos dorados. |
| **Océano** | Oscuro | Azul petróleo profundo con turquesa. |
| **Grafito** | Oscuro | Negro puro y grises neutros, acento ámbar (ideal para pantallas OLED). |
| **Ciruela** | Oscuro | Morado vino con acento rosa. |
| **Papel** | Claro | Cálido: fondo hueso, tinta café, índigo para lo que se toca y verde salvia. |
| **Terracota** | Claro | Crema durazno con barro cocido. |
| **Niebla** | Claro | Gris azulado frío con azul acero. |
| **Lavanda** | Claro | Lila suave con violeta ciruela. |
| **Girasol** | Claro | Crema mantequilla con azul cobalto. |

Tocá uno y se aplica al instante, sin cerrar la ventana, así podés ir y volver comparando. La
elección queda en el navegador (para que no parpadee al abrir) y también en la hoja `Config`
(clave `theme`), así te sigue al celular o a otra computadora.

---

## Cómo funciona el presupuesto

Las reglas que gobiernan todos los números, para que nada te sorprenda:

- **Cada categoría es un sobre.** `disponible = lo que traía del mes pasado + lo asignado este
  mes + el movimiento del mes`. Lo que no gastás se arrastra al mes siguiente.

- **El ingreso no cae en una categoría, cae en *Ready to Assign*** y de ahí lo repartís. Si
  registrás un ingreso y le asignás categorías en el mismo formulario, la app hace las dos
  cosas de un tirón. Cuando ese número es distinto de cero aparece un banner arriba de Plan y
  Home: verde con lo que falta asignar, o rojo si asignaste más de lo que tenés. En cero no se
  muestra nada, porque cada peso ya tiene un trabajo.

- **El banner se toca para cuadrar.** Abre *Move money* con *Ready to Assign* de un lado y el
  monto ya cargado: elegí de qué sobre sacarlo (si asignaste de más) o a cuál mandarlo (si te
  sobra) y listo. Esto es lo que usás, por ejemplo, después de corregir el saldo real de una
  cuenta con *Adjust balance* y quedar en rojo.

- **Gastar con tarjeta de crédito mueve dinero dos veces.** Si gastás $20 de Transporte con
  la tarjeta X, se descuentan $20 de Transporte **y** se apartan $20 en la categoría de pago de
  X (grupo *Credit Card Payments*), que es la plata reservada para pagar esa tarjeta. Cuando
  pagás la tarjeta (transferencia de una cuenta débito hacia la tarjeta), ese sobre se vacía y
  la deuda baja.

- **Si te sobregirás, la app no finge que hay plata.** Un sobre en negativo pagado en efectivo
  no arrastra el negativo: se descuenta del *Ready to Assign* del mes siguiente. Un sobregiro
  con tarjeta no se reserva para el pago — es deuda que quedó descubierta y se ve.

- **Mover presupuesto entre sobres** no crea ningún movimiento: tocá una categoría en Plan y
  usá *Move money*. El otro lado del movimiento puede ser otro sobre o *Ready to Assign*.

- **Lo programado a futuro no cuenta todavía.** Un movimiento con fecha posterior a hoy no
  suma al saldo ni al presupuesto hasta que llega su día.

- **Las cuentas `tracking` quedan fuera del presupuesto.** Suman al patrimonio y nada más.

---

## Menú Budget

| Opción | Para qué |
|---|---|
| Setup sheets | Crea las hojas que falten. Es seguro correrlo varias veces: las categorías de ejemplo solo se crean en una instalación nueva. |
| Import from YNAB | Solo si venís de YNAB (ver el apéndice). |
| Install daily trigger | Activa los movimientos programados. |
| Run scheduled transactions now | Fuerza la corrida sin esperar a mañana. |
| Rebuild snapshots | Borra los saldos mensuales calculados para que se recalculen. Si algún número se ve raro, esto es lo primero que hay que probar. |
| Run self test | Verificaciones del motor de cálculo. Resultado en *Registro de ejecuciones*. |
| Benchmark | Cuánto tarda en cargar un mes. |

---

## Cómo publicar cambios

Si recibís una versión nueva de los archivos y la pegás en el editor, la URL **no** se
actualiza sola:

**Implementar › Gestionar implementaciones** › ícono de lápiz › *Versión*: **Nueva versión** ›
**Implementar**. La URL se mantiene.

Pegá siempre los **cuatro** archivos juntos: una versión nueva suele tocar más de uno, y si
mezclás versiones la interfaz puede quedar a medias.

---

## Problemas frecuentes

**No aparece el menú Budget.**
Recargá la pestaña del Spreadsheet y esperá unos segundos: el menú se crea al abrir el archivo.
Si sigue sin aparecer, revisá en el editor que `Codigo` se haya guardado.

**La app carga en blanco o dice "Could not load the budget".**
Casi siempre es que falta uno de los tres HTML o el nombre no es exacto (`Index`, `Estilos`,
`Script`, sin extensión). Revisá también *Ejecuciones* en el editor para ver el error real.

**Plan no muestra las categorías de ejemplo.**
Solo se crean en un Spreadsheet nuevo. Si ya tenías categorías o movimientos (o importaste de
YNAB), no se agregan, para no mezclarse con tu presupuesto. Podés crearlas a mano con
*Add category*.

**"Missing sheet X. Run Budget > Setup sheets."**
Se borró una hoja a mano. Corré *Setup sheets*.

**Cambié el código y la app sigue igual.**
Falta publicar versión nueva (ver *Cómo publicar cambios*). El editor no republica solo.

**Un gasto de hoy aparece como programado, o en otro mes.**
La zona horaria del Spreadsheet no es la tuya. Corregila en *Archivo › Configuración* (paso 1)
y recargá la app.

**Borré sin querer mis sobres fijados o quiero resetearlos.**
Borrá la fila `pinnedCategories` de la hoja `Config` y elegilos de nuevo desde Home › Edit.

**El trigger no corre.**
*Activadores* (ícono de reloj) en el editor: debe existir uno para
`runScheduledTransactions`. Si falló, ahí se ve el error. Reinstalalo con
*Install daily trigger*, que primero borra el anterior.

**Un ingreso programado se posteó dos veces.**
No debería: cada regla guarda el último mes en que corrió. Si pasó, borrá la fila duplicada en
la hoja `Transactions` y corré *Rebuild snapshots*.

---

## Límites conocidos

- **Un solo tipo de moneda.** Se configura en la hoja `Config` (clave `currency`).

- **La interfaz está en inglés.** Las categorías de ejemplo y esta guía están en español.

- **Cada carga lee todas las transacciones.** Los saldos de cuenta son acumulativos, así que no
  hay forma de leer solo el mes visible. Con miles de líneas sigue siendo una sola lectura y va
  bien; medí con *Benchmark* en tu cuenta. Si algún día se pone lento, la salida es archivar
  años viejos en otro Spreadsheet.

- **No hay adjuntos, ni conciliación bancaria automática, ni importación de movimientos del
  banco.** Todo se digita a mano, que es el punto de este flujo.

---

## Apéndice: venir desde YNAB

Si ya usabas YNAB, podés traer todo tu historial (cuentas, categorías, movimientos y lo asignado
mes a mes) en vez de empezar de cero. Hacelo **después del paso 3 y antes del paso 8**: la
importación **reemplaza** cuentas, categorías (incluidas las de ejemplo), movimientos y
presupuestos por los de YNAB. Tarda unos 2 minutos con un historial largo.

En YNAB: *Budget Settings › Export budget data*. Bajás un `.zip` con dos CSV.

1. En el Spreadsheet: **Archivo › Importar › Subir**, elegí el CSV del **Register**, y en
   *Tipo de importación* seleccioná **Insertar hojas nuevas**. **Antes de confirmar, desmarcá la
   casilla "Convertir texto en números, fechas y fórmulas".** YNAB exporta las fechas en formato
   `MM/DD/YYYY` (mes/día); si tu Spreadsheet tiene configuración regional día/mes (la mayoría de
   países hispanohablantes), Sheets va a leer mal cualquier fecha donde el día sea ≤12 — por
   ejemplo `07/09/2026` (9 de julio) queda guardada como 7 de septiembre — y eso descuadra
   silenciosamente meses enteros del presupuesto, sin ningún error visible. Dejar el texto sin
   convertir evita el problema por completo. Renombrá la hoja resultante a exactamente
   `_ImportRegister`.
2. Lo mismo con el CSV del **Plan** (misma casilla desmarcada), renombrada a `_ImportPlan`.
3. **Budget › Import from YNAB**. La primera corrida no importa nada: crea una hoja
   `_ImportAccounts` con tus cuentas y el tipo que dedujo.
4. **Revisá `_ImportAccounts`.** Es el único paso que necesita criterio humano. La columna
   `type` acepta tres valores:

   | tipo | qué significa | cómo lo deduce |
   |---|---|---|
   | `debit` | efectivo, banco, ahorros: dinero que tenés | tiene transacciones categorizadas |
   | `credit` | tarjeta de crédito: dinero que debés | tiene su categoría en *Credit Card Payments* |
   | `tracking` | inversiones y activos: suma al patrimonio pero no se presupuesta | ninguna transacción categorizada |

   Corregí lo que esté mal y guardá.
5. **Budget › Import from YNAB** otra vez. Confirmá.
6. Leé el reporte al final. Compará los saldos por cuenta contra los de YNAB: deben coincidir
   al centavo. Si el reporte muestra una advertencia de fechas (⚠️), volvé al paso 1: borrá
   `_ImportRegister` y `_ImportPlan`, reimportalos con la casilla de conversión desmarcada, y
   corré la importación de nuevo — no sigas adelante con esa advertencia activa, porque significa
   que el presupuesto de varios meses va a estar mal aunque el conteo de filas se vea correcto.

Después de importar podés borrar `_ImportRegister`, `_ImportPlan` y `_ImportAccounts`, y seguir
con el paso 4 (moneda). En el paso 8 ya no hace falta crear cuentas ni categorías.

### Límites de la importación

- **La categoría de pago de tarjeta no reproduce el histórico de YNAB al 100%.** El motor
  reproduce exacto 3,451 de las 3,528 filas del export de prueba; las 77 restantes son las tres
  categorías *Credit Card Payments*, donde YNAB aplica una heurística interna de cobertura que
  no se puede deducir desde un CSV. Por eso la importación **bloquea los valores de YNAB** como
  saldo de cierre de cada mes ya terminado: el estado con el que abrís la app es exacto, y de ahí
  en adelante manda la regla del motor, que es determinista y está documentada arriba.

- **Ready to Assign arranca en cero.** El export de YNAB no incluye ese número, así que no hay
  contra qué compararlo. La importación normaliza la serie para que el mes actual quede en cero
  (lo normal en un presupuesto al día) y el reporte te dice de cuánto fue el ajuste. Si tu YNAB
  muestra otra cosa, corregilo asignando o desasignando esa diferencia.

### Problemas frecuentes al importar

**Plan muestra todo en $0 (o una cuenta tiene un saldo que no corresponde), pese a que la
importación no dio ningún error.**
Es el síntoma de que Sheets leyó mal las fechas del Register al importarlo (ver el paso 1 de
este apéndice): con configuración regional día/mes, una fecha como `07/09/2026` (9 de julio en
formato de YNAB) se guarda como 7 de septiembre. El conteo de filas importadas da bien porque
cada transacción sigue existiendo — lo que cambia es a qué mes queda asignada, así que el
presupuesto del mes que estás mirando puede aparecer vacío mientras esa actividad quedó en otro
mes. Solución: borrá `_ImportRegister` y `_ImportPlan`, volvé a importar los dos CSV con
**"Convertir texto en números, fechas y fórmulas" desmarcado**, y corré *Import from YNAB* de
nuevo (no hace falta rehacer `_ImportAccounts`, ya tiene lo que necesita). El reporte de la
importación avisa automáticamente con un ⚠️ si detecta este patrón, comparando la actividad
reconstruida contra la columna `Activity` del propio export de YNAB.

**Los números de un mes viejo no cuadran.**
Los meses que ya habían terminado al importar están bloqueados con los valores de YNAB
(columna `locked` en la hoja `Snapshots`) y no se recalculan. Si editás una transacción de esos
meses, el saldo de la cuenta cambia pero el presupuesto histórico no. Es intencional. El mes en
curso al importar no se bloquea, así que lo que cargues en la app sí pasa al mes siguiente.

**Al empezar el mes, las bolsitas aparecen llenas antes de que llegue el ingreso.**
Pasaba con importaciones hechas con versiones anteriores, que bloqueaban también el mes en curso.
Pegá el `Codigo` nuevo y publicá una versión: la app corrige la hoja sola al abrirse, una única
vez. **No hace falta reimportar**, y reimportar borraría lo que cargaste en la app desde entonces.
*Rebuild snapshots* no lo arregla, porque no toca las filas `locked`.
