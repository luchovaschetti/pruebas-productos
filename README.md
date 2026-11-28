# pruebas-productos

Prototipos de productos propios. Se publica con GitHub Pages desde la raíz del repo, así que las páginas quedan en `https://luchovaschetti.github.io/pruebas-productos/docs/<carpeta>/`.

| Prueba | Carpeta | Qué hace |
|---|---|---|
| Tilde (nombre provisorio) | `docs/tilde/` | Lee facturas argentinas (QR de ARCA + texto del PDF), valida CUIT e importes y exporta a Excel. Todo corre en el navegador, sin backend. |
| Tilde Ganancias | `docs/ganancias/` | Clasifica las facturas del año por rubro del F.572, controla que estén a tu nombre y deja los datos listos para copiar en SiRADIG. |
| Tilde Tarjetas | `docs/tarjetas/` | Lee resúmenes de tarjeta (PDF, Excel, CSV o foto) de varias tarjetas a la vez: vencimientos, saldo a pagar, consumos por categoría, suscripciones, impuestos, cuotas futuras y movimientos sin clasificar. Exporta a Excel. Todo corre en el navegador. |
| ¿Qué hago con mis pesos? | `docs/pesos/` | Compara plazo fijo (tasa por banco), billeteras/money market, plazo fijo UVA, dólar MEP y MEP con rendimiento para un monto y plazo, con inflación esperada y escenarios de suba del dólar, punto de equilibrio contra el MEP e histórico real. Tasas editables a mano. Datos de DolarApi y ArgentinaDatos. |
| Dólar hoy | `docs/dolar/` | PWA del dólar: cotizaciones con variación, brecha y spread, histórico con gráfico, conversor, otras monedas, USDT por exchange, cripto, plazos fijos por banco e índices (riesgo país, inflación, UVA). Datos de DolarApi, ArgentinaDatos, CriptoYa y CoinGecko. Instalable en el iPhone desde Safari. |
| Teleprompter | `docs/teleprompter/` | Pegás un texto largo y se abre el teleprompter, que escucha el micrófono (Web Speech API) y desplaza el texto según lo que vas diciendo. Modo manual de velocidad fija como alternativa. Todo corre en el navegador. |
| Copiloto de entrevista (POC) | `docs/copiloto/` | Captura el audio de Teams (pestaña, pantalla o BlackHole), lo transcribe con Deepgram y consulta a Claude con tu contexto; las respuestas salen en una ventana aparte. Las API keys quedan solo en el navegador. |
| Hola | `docs/hola/` | Página de prueba estática, para comparar GitHub Pages con Cloudflare Pages. |

Para agregar una prueba nueva: crear `docs/<nombre>/index.html` y sumarla a `docs/index.html`.
