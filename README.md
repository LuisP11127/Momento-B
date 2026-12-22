# Momento-B

Scanner de criptomonedas de Binance por medias móviles.

Recorre **todos los pares de Binance Spot y Futuros USDⓈ-M (perpetuos)** y lista
las criptomonedas en las que:

```
MA(7) > MA(25)   y   MA(7) < MA(99)
```

Es decir: la media corta ya ha cruzado por encima de la media de 25, pero
todavía no ha alcanzado la de 99. Las medias son simples (SMA) sobre el precio
de cierre, las mismas que dibuja Binance por defecto en sus gráficos.

## Versión web (en el navegador)

`docs/index.html` es el scanner completo en una sola página: se abre en el
navegador del móvil o del ordenador, pulsas **Escanear** y aparecen las monedas
con sus gráficos. Las peticiones a Binance salen **desde tu propio navegador y tu
conexión**, así que no hace falta ningún servidor ni tener el ordenador encendido.

Binance bloquea las conexiones que llegan desde servidores en la nube (GitHub
Actions o Codespaces, en cualquier región): esta versión evita ese problema
porque no pasa por ningún servidor.

### Publicarla con GitHub Pages

GitHub Pages es gratis en repositorios públicos (en privados hace falta GitHub Pro).

1. **Settings → General → Danger Zone → Change visibility → Public** (el código no
   contiene claves ni datos personales).
2. **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. **Actions → Web → Run workflow**. Al terminar, la web queda en
   `https://<tu-usuario>.github.io/Momento-B/`. Guárdala en favoritos o en la
   pantalla de inicio del móvil.

El workflow `Web` vuelve a publicarla en cada cambio en `main` y una vez al día,
con la lista de acciones tokenizadas (bStocks) actualizada en `bstocks.json`.

Si prefieres mantener el repositorio privado, cualquier alojamiento de páginas
estáticas sirve. Por ejemplo, en Cloudflare Pages conecta el repositorio con el
comando de compilación `pip install -r requirements.txt && python -m momento_b.web site --bstocks`
y la carpeta de salida `site`.

Tras cambiar la plantilla de la página, regenera la web con
`python -m momento_b.web docs`.

### Seguimiento

Cada escaneo de la web (con **Guardar en seguimiento** marcado) guarda las monedas
encontradas, con su precio en ese momento, en un apartado **«Seguimiento 1 de
octubre»**, **«Seguimiento 2 de octubre»**… Si escaneas varias veces el mismo día,
se añaden las monedas nuevas y cada una conserva el primer precio del día.
Cada día del seguimiento es una **vela diaria de Binance**: empieza a las
**00:00 UTC** y lleva la fecha con que Binance la muestra en tu hora. Por ejemplo,
en UTC-5 la vela que empieza el 1 de octubre a las 00:00 UTC aparece en Binance
como la del 30-09 (abre a las 19:00 del 30): un escaneo hecho el 1 de octubre a
mediodía va a «Seguimiento 30 de septiembre», y desde las 19:00 de ese día, a
«Seguimiento 1 de octubre». Los gráficos muestran las velas en tu hora, igual que
Binance.

En la pestaña **Seguimiento** de la web:

- un apartado por día (el más reciente abierto) con las columnas **Moneda**,
  **Precio** del día del seguimiento (el del momento del escaneo), **Precio actual**,
  **Mínimo** y **Máximo** desde la hora del escaneo (con cuánto se alejaron del
  precio del seguimiento), **Rumbo al 50**, **Variación** (del precio del seguimiento
  al actual) y la hora del **Escaneo**, y un resumen: media, cuántas suben y bajan, la mejor y la
  peor. Mínimo, máximo y variación cuentan solo lo que pasó después del escaneo. Los
  precios se piden a Binance desde tu navegador (spot y futuros) y se actualizan
  cada minuto. El mínimo y el máximo salen de las velas de Binance desde ese
  momento (el primer tramo con velas de 1 minuto, empezando en el minuto del
  escaneo); se guardan en el navegador y en cada visita solo se descargan las velas
  nuevas;
- **Rumbo al 50**: cuántos días tardó el máximo en llegar a **+50 %** sobre el precio
  del seguimiento, contados desde la hora del escaneo y redondeando hacia arriba (en
  las primeras 24 horas es «1 día»), y la fecha en que llegó. Esa fila se pinta de
  verde y se queda así aunque luego baje. El momento se busca con velas de 1 o 5
  minutos;
- **estrellas**: la estrella deja fijada una moneda **en un día** del seguimiento:
  ese día aparece primero y los demás días donde esté la moneda no cambian. En la
  tabla del seguimiento va al día de esa tabla; en las tarjetas del escáner y en su
  gráfico ampliado, al día del escaneo. Cuenta el mercado: la de spot y la de futuros
  se marcan por separado. Las estrellas de antes (que no tenían día) pasan solas al
  día en que se pusieron;
- **Por día / Llegaron a +50 % / Indicador de giro**: la segunda vista junta en una sola lista las monedas de
  todos los días que llegaron a +50 % (sin quitar nada de los días), con el día del
  seguimiento de cada una: primero las que tienen estrella y después de la que llegó más
  recientemente a la más antigua. Cada moneda sale una sola vez, con el día de seguimiento
  más antiguo en que llegó (y «+N» si llegó también desde otros N días); si le pusiste
  estrella en otro día, esa fila sale también. La primera vez revisa el máximo de todas las
  monedas (se ve el progreso); después queda guardado en el navegador y las que aún no
  llegaron se vuelven a mirar cada 15 minutos. La tercera es el análisis del
  [indicador de giro](#indicador-de-giro);
- columna **Giro**: la puntuación de giro de cada moneda al escanearla;
- filtros **Todos / Spot / Futuros / No repetidas** y orden por subida, bajada,
  moneda u orden del escaneo (las monedas con estrella van siempre primero);
- al pulsar una moneda se abre su gráfico (1D por defecto) con una línea en el
  precio del seguimiento y una flecha en la vela de ese día;
- **Borrar** quita un día.

### Indicador de giro

Una **puntuación de 0 a 100** de un posible cambio de tendencia al alza, que aparece en
cada tarjeta del escáner (**Giro 72**), en el gráfico ampliado (con cada parte) y en la
columna **Giro** del seguimiento. El orden **Mayor puntuación de giro** pone primero las
más altas: verde desde 70, azul de 55 a 69. Solo usa velas **ya cerradas** al escanear
(la que se está formando no cuenta), así que se puede calcular igual para los días
pasados y comparar con lo que pasó después. Cada parte va de 0 (en contra) a 100 (a favor):

| Parte | Qué mira |
| --- | --- |
| Estructura | cierre sobre la MA25, MA7 subiendo y pendiente de la MA25 |
| Volumen | volumen de las 3 últimas velas frente a las 20 anteriores |
| Velas verdes | parte del volumen de las 10 últimas velas que fue en velas alcistas |
| OBV | saldo de volumen de las 20 últimas velas |
| Flujo comprador | compras a mercado (*taker*) sobre el volumen total, y si aumentan |
| Momento | RSI(14) en zona de giro (45–65) y subiendo; histograma del MACD girando al alza |
| Confirmación | en otra temporalidad (1D, o 4h si escaneas en 1D): cierre y MA7 sobre la MA25 |
| Futuros | solo futuros: interés abierto y precio en 24 h, y la financiación |
| BTC | BTC en la misma temporalidad: cierre y MA7 sobre la MA25 |

La puntuación es la media ponderada de las partes que tienen datos. **Seguimiento →
Indicador de giro → Analizar historial** la calcula para cada moneda del seguimiento tal
como estaba al escanearla y la compara con lo que pasó en los **7 días siguientes**: si
llegó a **+20 %** sobre el precio del seguimiento sin caer antes un **−10 %** (con velas de
15 minutos; si las dos cosas pasan en la misma vela, cuenta como caída), y si llegó a
**+50 %** («Rumbo al 50»). Muestra qué porcentaje lo logró por tramos de puntuación
(70–100, 55–69, 40–54, 0–39), cuánto separa cada parte (con la parte a favor frente a en
contra; hacen falta 15 entradas de cada lado) y propone pesos: **Aplicar pesos
propuestos** los usa en adelante (también en GitHub, en `docs/seguimiento/giro.json`) y
**Volver a los pesos por defecto** deshace el cambio. Los pesos propuestos salen de esas
mismas entradas: con pocas, los porcentajes cambian mucho. El análisis se guarda en el
navegador; después solo se analizan las monedas nuevas y las que aún esperan sus 7 días.
Binance guarda el interés abierto de los últimos 30 días: las monedas más antiguas se
analizan sin esa parte.

**Libro de órdenes.** Cada escaneo con **Guardar en seguimiento** lee tres veces, con unos
segundos entre lecturas, las 100 mejores órdenes de compra y de venta de cada moneda y
guarda un resumen con el seguimiento: diferencial, USDT en órdenes a ±1, 2 y 5 % del precio,
hasta dónde llegan y la orden más grande de cada lado (el «muro»), con su distancia, su
tamaño frente a la mediana y en cuántas lecturas seguía ahí. Por ahora no entra en la
puntuación: cuando haya bastantes días se podrá medir igual que las demás partes.

### Prioridad

La etiqueta **Prioridad** marca las monedas de la lista cuya **vela diaria en curso**, en el
momento del escaneo, tiene:

- **20 % o más de rango** (del mínimo al máximo del día), y
- **13 M USDT o menos de volumen** en el día.

No quita ninguna moneda: sale en la tarjeta, en el gráfico ampliado y en el seguimiento, y el
filtro **Solo prioridad** deja solo esas. Se usa siempre la vela de 1D, aunque escanees en otra
temporalidad. Si la moneda está en spot y en futuros decide la vela de futuros, y se marcan las
dos. Se guarda con el seguimiento como `"prioridad": {"rango": 25.1, "volumen": 5000000}` (solo en
las que la cumplen), también en el escaneo diario.

En una simulación con velas de 1 hora de 1296 pares (enero de 2023 a diciembre de 2026) con la
lista de las 16:00 UTC, llegaron a +50 % en 10 días el **16,3 %** de las marcadas y el **5,4 %** de
toda la lista; cayeron −20 % sin llegar el 21 % y el 16 %. Sale menos de una al día de media, y dos
de cada tres días ninguna. La mayoría no llega a +50 %: es una referencia, no una recomendación
de inversión.

### Escaneo diario automático

El workflow **Escaneo diario** (`.github/workflows/escaneo-diario.yml`) escanea Binance
**todos los días a las 16:00 UTC** (11:00 en Lima) desde los servidores de GitHub, sin
que tengas que abrir la web ni tener el ordenador encendido. Guarda las monedas
encontradas en el seguimiento igual que la web al pulsar **Escanear** con **Guardar en
seguimiento**: precio, hora, puntuación de giro (con los pesos en uso) y libro de órdenes.
Si ese día ya habías escaneado desde la web, solo añade las monedas nuevas (las que ya
estaban conservan su primer precio). Después vuelve a publicar la web.

- **Filtros**: los del último escaneo de la web guardado en el seguimiento (mercado,
  velas y volumen mínimo), que la web sube a `docs/seguimiento/escaneo.json` cuando
  cambian (hace falta tenerla conectada con GitHub). Los filtros que se aplican después
  del escaneo no cuentan: el seguimiento guarda siempre todas las monedas.
- **Día**: el de la vela diaria de Binance en tu zona horaria (la del navegador, guardada
  también en `escaneo.json`): a las 16:00 UTC, en Lima, es el seguimiento del día anterior,
  como si escanearas a las 11:00 desde la web.
- **Quién lo lanza**: el Worker de Cloudflare `reloj-momento-b`, a las 16:00 UTC en punto.
  El horario propio de GitHub no sirve para esto: retrasa los workflows programados
  horas (a veces hasta el día siguiente) y algunos días se los salta; en cambio, uno
  lanzado desde fuera arranca en segundos. El Worker necesita el secreto `GITHUB_TOKEN`
  (en Cloudflare: **Workers → reloj-momento-b → Settings → Variables and Secrets**): una
  clave *fine-grained* de GitHub con acceso a este repositorio y el permiso **Actions: Read
  and write**. Su página (`https://reloj-momento-b.<tu-subdominio>.workers.dev`) dice si
  la clave está puesta. Para cambiar la hora, cambia su Cron Trigger en Cloudflare.
- **Respaldo**: el workflow tiene además su propio horario (17:30 UTC) por si el Worker
  falla; no hace nada si ese día ya hubo un escaneo desde las 16:00 UTC, ni si GitHub lo
  arranca después de medianoche UTC.
- El resultado de cada ejecución (las monedas con su puntuación y los avisos) se ve en
  **Actions → Escaneo diario**. También se lanza a mano con **Run workflow** (a mano
  escanea siempre).
- Usa el mismo código que la web para la puntuación y el libro de órdenes, pasado a Python
  (`momento_b/giro.py`); una prueba comprueba que los dos dan lo mismo.

**Dónde se guarda.** Siempre en el navegador donde escaneas. Para tenerlo también
en el repositorio, y verlo igual en el móvil y en el ordenador, pulsa **Guardar
también en GitHub** y pega una clave de GitHub (*fine-grained token*) creada en
<https://github.com/settings/personal-access-tokens/new> con:

- **Repository access → Only select repositories →** este repositorio;
- **Permissions → Repository permissions → Contents → Read and write**.

La clave se guarda solo en ese navegador y solo se envía a GitHub. Cada día queda
como un archivo `docs/seguimiento/AAAA-MM-DD.json` y las estrellas en
`docs/seguimiento/estrellas.json`; el workflow `Web` los une en `seguimiento.json`
al publicar la página (en otros dispositivos aparece en un minuto). Lo que
escaneas sin conexión con GitHub se sube al conectarlo.

**Cuánto dura.** En GitHub, para siempre: los archivos se quedan en el repositorio
hasta que los borres (cada moneda ocupa alrededor de 1 KB con su puntuación de giro y su
libro de órdenes: un día de 30 monedas, unos 30 KB). Solo en el
navegador, hasta que borres los datos del sitio; si se llena (unos 2,5 MB), olvida
primero los días más antiguos que ya están en GitHub. La clave de GitHub caduca en
la fecha que elegiste al crearla: cuando pase, la web avisa de que no puede subir y
guarda los días como pendientes en el navegador; crea otra clave y vuelve a
conectar para subirlos.

## Instalación

Requiere Python 3.10 o superior.

```bash
pip install -r requirements.txt
```

No hace falta API key: solo se usan endpoints públicos de datos de mercado.

## Uso

```bash
python -m momento_b                  # spot + futuros, velas de 4h, pares en USDT
python -m momento_b -i 1d            # velas diarias
python -m momento_b -m futures -i 1h # solo futuros, velas de 1h
python -m momento_b --min-volumen 5000000 --top 20
python -m momento_b --max-velas 5    # solo cruces MA7/MA25 de las últimas 5 velas
python -m momento_b --csv senales.csv --json senales.json
```

Al terminar, el scanner abre en el navegador una página con los gráficos de
las monedas encontradas (ver [Gráficos interactivos](#gráficos-interactivos)).

Ejemplo de salida (datos ilustrativos):

```
Momento-B · MA(7) > MA(25) y MA(7) < MA(99) · velas 4h · 2026-10-01 15:19 UTC

SPOT (USDT) — 57 coincidencias de 402 analizadas
#  Símbolo     Precio     MA7        MA25       MA99       Dist. MA99  Velas 7>25  Var. 24h  Vol. 24h
-  ----------  ---------  ---------  ---------  ---------  ----------  ----------  --------  --------
1  XXXUSDT        1.0204     1.0033    0.97658     1.0069      +0.36%           4    -4.09%   805.70M
...
```

### Columnas

| Columna        | Significado |
|----------------|-------------|
| `Precio`       | Último precio (cierre de la vela en curso). |
| `MA7/MA25/MA99`| Valor de cada media en la última vela evaluada. |
| `Dist. MA99`   | Cuánto (%) tiene que subir la MA7 para tocar la MA99. Cuanto menor, más cerca del cruce. |
| `Velas 7>25`   | Velas seguidas que lleva la MA7 por encima de la MA25 (`1` = cruzó en la última vela). Con `+` el cruce es anterior al histórico descargado. |
| `Var. 24h`     | Variación del precio en 24 h. |
| `Vol. 24h`     | Volumen negociado en 24 h, en la moneda de cotización. |

### Opciones

| Opción | Por defecto | Descripción |
|--------|-------------|-------------|
| `-m, --mercado {spot,futures,ambos}` | `ambos` | Mercado a escanear. |
| `-i, --intervalo` | `4h` | Temporalidad: `1m 3m 5m 15m 30m 1h 2h 4h 6h 8h 12h 1d 3d 1w 1M`. |
| `-q, --quote` | `USDT` | Moneda de cotización (`USDT`, `USDC`, `BTC`...). `ALL` para todas. |
| `--mas RAPIDA MEDIA LENTA` | `7 25 99` | Periodos de las medias. |
| `--min-volumen N` | `0` | Descarta pares con menos volumen 24 h (se filtran antes de descargar velas). |
| `--max-velas N` | — | Solo señales cuyo cruce MA7/MA25 fue hace N velas o menos. |
| `--solo-cerradas` | no | Ignora la vela en curso. Por defecto se incluye, igual que en el gráfico de Binance. |
| `--incluir-stables` | no | No descarta stablecoins/fiat como base (USDC, FDUSD, EUR...). |
| `--incluir-acciones` | no | No descarta las acciones tokenizadas de Binance (bStocks). |
| `-o, --orden` | `distancia` | `distancia` (a la MA99), `cruce` (más reciente), `volumen`, `variacion`, `simbolo`. |
| `--top N` | — | Muestra solo las N primeras de cada mercado. |
| `--csv / --json ARCHIVO` | — | Exporta los resultados (el JSON incluye las velas de cada moneda). |
| `--html ARCHIVO` | `reportes/…` | Ruta del informe con los gráficos. |
| `--graficos INTERVALO…` | `2h 4h 8h 12h 1d` | Temporalidades que se pueden ver en los gráficos. |
| `--sin-grafico` | no | No genera el informe con los gráficos. |
| `--no-abrir` | no | Genera el informe pero no lo abre en el navegador. |
| `--servir` / `--puerto N` | no / `8000` | Abre el informe por `http://localhost` (automático en Codespaces). |
| `--workers N` | `8` | Descargas en paralelo. |
| `--spot-url / --futures-url` | API oficial | URL base alternativa de la API. |

## Gráficos interactivos

Después de cada escaneo se genera `reportes/momento-b_<intervalo>_<fecha>.html`
y se abre en el navegador. Es un solo archivo que puedes guardar o compartir.

- Una tarjeta por moneda con su gráfico de velas y las tres medias, con los
  colores de Binance: MA(7) amarillo, MA(25) rosa y MA(99) morado.
- **Gráfico: 15m … 1D … 1W** cambia la temporalidad de todos los gráficos (por
  defecto **1D**). Cada cambio vuelve a pedir a Binance las velas del momento.
  La fila «Cumple en» de cada tarjeta marca en qué temporalidades (2h, 4h, 8h,
  12h y 1D) se cumple también MA(7) > MA(25) y MA(7) < MA(99).
- **Tamaño S / M / L** cambia el tamaño de todas las tarjetas.
- Al pulsar una tarjeta, o el botón de ampliar, el gráfico se abre a pantalla completa:
  - rueda del ratón o pellizco para acercar y alejar, y arrastrar para moverse en el tiempo;
  - botones `−` / `+` y «ver todo el historial» (teclas `-`, `+` y `0`);
  - carga el máximo de velas que da Binance en una petición (1000 en spot y 1500 en
    futuros); al alejar o desplazarse hasta el borde izquierdo descarga las anteriores,
    y «ver todo el historial» las descarga hasta el inicio de la moneda (como mucho 40
    páginas). Las tarjetas usan las velas del escaneo, porque solo muestran las últimas;
  - al pasar el ratón (o el dedo) se ven apertura, máximo, mínimo, cierre, la **variación de la
    vela** (de la apertura al cierre, en verde o rojo), el valor de cada media y el volumen con
    sus medias en esa vela; sin el ratón encima, los de la última vela;
  - barras de volumen abajo, con su **MA(5)** (amarilla) y su **MA(25)** (rosa);
  - selector de temporalidad propio, que también descarga velas nuevas al cambiar (un punto
    marca dónde también se cumple la condición);
  - `←` / `→` pasan a la moneda anterior o siguiente y `Esc` cierra;
  - enlace directo al par en Binance.
- Filtros por mercado (**Todos**, **Spot**, **Futuros** y **No repetidas**, que muestra cada
  moneda una sola vez y, si está en los dos mercados, se queda con la de spot), búsqueda
  por símbolo y los mismos órdenes que en la terminal.
- **Filtros** después de escanear (no hace falta volver a escanear; se combinan entre sí,
  se recuerdan en el navegador y el seguimiento guarda siempre todas las monedas):
  - **Solo velas cerradas**: quita las monedas que cumplen la condición solo gracias a la
    vela que todavía se está formando;
  - **Solo prioridad**: las que llevan la etiqueta [Prioridad](#prioridad);
  - **Cruce reciente**: la MA rápida cruzó por encima de la media hace como mucho N velas
    (de la temporalidad del escaneo);
  - **Acumulación**: velas diarias seguidas, hasta la última cerrada, con el cuerpo
    (de la apertura al cierre, sin mechas) entre −X % y +X % durante al menos N días.
    La vela de hoy no cuenta. Al activarlo los gráficos pasan a 1D, una franja marca esas
    velas y cada tarjeta dice cuántos días lleva y entre qué variaciones.
- «Cargar informe» (o arrastrar un archivo a la página) abre otro informe `.html`
  o un `.json` generado con `--json`.

Necesita conexión a internet para cargar la librería de gráficos
([TradingView Lightweight Charts](https://www.tradingview.com/lightweight-charts/)).

## Qué pares se analizan

- **Spot**: pares con estado `TRADING` en la moneda de cotización elegida.
- **Futuros**: contratos USDⓈ-M **perpetuos** en estado `TRADING`. Se excluyen
  los trimestrales, los índices (p. ej. `BTCDOMUSDT`) y los de activos no cripto.
- Se descartan por defecto las stablecoins y monedas fiat como activo base.
- En spot se descartan también las **acciones tokenizadas** de Binance
  (*bStocks*: AAPLB, NVDAB, SPYB…), que cotizan en USDT como si fueran
  criptomonedas. Para saber cuáles son se consulta la lista de productos de la
  web de Binance; si no responde, el scanner avisa y no las descarta.
  `--incluir-acciones` las mantiene.
- Los pares con menos de 99 velas de historial se cuentan aparte como
  "sin historial suficiente".

Al final se indica qué monedas cumplen la condición en spot y en futuros a la vez.

## Límites de la API

El scanner respeta el límite de peso por minuto de Binance (lo lee de
`exchangeInfo` y de la cabecera `X-MBX-USED-WEIGHT-1M`), espera si se acerca al
límite y reintenta ante errores `429` o de red. Un escaneo de spot + futuros en
USDT supone una petición de velas por par (del orden de 400 en spot y 500 en
futuros), por debajo del límite por minuto de ambos mercados.

En la versión web, cada petición tiene un tiempo máximo (20 s; más para las
listas grandes): si Binance no responde se corta y se repite, hasta 4 veces. Los
pares que aun así fallan se vuelven a intentar al final, más despacio, y los que
sigan sin responder se nombran en el aviso. Si fallan muchos seguidos (se cortó la
conexión), el escaneo de ese mercado se detiene y lo dice. El límite de peso se
comparte entre el escáner, los gráficos y el seguimiento.

Binance bloquea su API desde algunos países y desde servidores en la nube
(respuesta `451`/`403`). En spot el scanner de Python pasa entonces a
`data-api.binance.vision` y en futuros a `www.binance.com`, que sirven los mismos datos
públicos y sí responden desde ahí; si tampoco responden, lo indica y sigue con el otro mercado.

## Ejecutarlo en GitHub

El workflow `.github/workflows/scanner.yml` pasa los tests y hace un escaneo real:

- se ejecuta solo en cada pull request y en cada cambio en `main`;
- en **Actions → Scanner → Run workflow** se lanza a mano eligiendo mercado,
  temporalidad y volumen mínimo.

El resultado se ve en el resumen de la ejecución, y el informe con los gráficos
se descarga en **Artifacts → momento-b**.

### Futuros y los servidores en la nube

Binance rechaza con el error `451` las conexiones a `api.binance.com` y
`fapi.binance.com` que llegan desde servidores en la nube: GitHub Actions y GitHub
Codespaces en cualquier región. El scanner de Python cambia entonces solo a otras
direcciones de Binance con los mismos datos públicos, que sí responden:
`data-api.binance.vision` para spot y `www.binance.com` para futuros (velas, libro de
órdenes, interés abierto y financiación). Así funciona el
[escaneo diario](#escaneo-diario-automático) de GitHub Actions.

Usar un proxy o una VPN para saltarse el bloqueo va contra las condiciones de
uso de Binance, así que no es una opción recomendada.

## Tests

```bash
pip install pytest
python -m pytest
```

Pruebas de la web en el navegador (Chromium con [Playwright](https://playwright.dev/)),
con Binance, GitHub y GitHub Pages simulados, así que no necesitan conexión con ellos:

```bash
cd tests/web
npm ci
npx playwright install chromium
npx playwright test
```

GitHub las corre en cada cambio (workflow `Scanner`, job `web`). Prueban el escáner, el
seguimiento, «Rumbo al 50», los filtros, las estrellas, el indicador de giro y su análisis,
el libro de órdenes, el guardado en GitHub y que el escaneo no se cuelgue con una red
inestable. Usan `docs/index.html`: tras cambiar la
plantilla, regenérala con `python -m momento_b.web docs`.
