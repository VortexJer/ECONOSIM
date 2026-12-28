<p align="center"><img src="docs/logo.svg" width="112" alt=""></p>
<h1 align="center">ECONOSIM</h1>
<p align="center">Una IA con 50 € y una factura que llega cada día.<br>Si el saldo llega a cero, se apaga.</p>
<p align="center">
  <a href="#la-idea">La idea</a> ·
  <a href="#lo-que-ha-salido">Lo que ha salido</a> ·
  <a href="#probarlo"><b>Probarlo</b></a> ·
  <a href="docs/como-funciona.md">Cómo funciona</a>
</p>

<p align="center"><img src="docs/cover.webp" alt="Una moneda de euro con un anillo que se va gastando, enchufada a un servidor"></p>

> **In English:** an AI starts with €50, pays for its own server and model calls, and dies at zero. Its world is a fake internet that mimics real services at real prices, with real market data whose dates are disguised. The conclusion so far: no AI reliably beat the index.

<p align="center"><img src="docs/vidas.webp" alt="Veinticuatro líneas que empiezan en 50 euros y van bajando día a día"></p>
<p align="center"><sub>Datos reales de un entrenamiento: la mejor IA de esa tanda, en 24 arranques distintos de la bolsa. Con el mismo dinero en el índice habrían quedado 15,59 €; sin invertir, 13,62 €.</sub></p>

## La idea

¿Sabría una IA ganarse la vida? Para averiguarlo sin arriesgar un euro, ECONOSIM le construye un mundo entero:

- **Un internet falso con precios reales.** Imita servicios como Hetzner, OpenRouter, Alpaca o Stripe: mismas direcciones, mismos errores, mismas tarifas.
- **Facturas de verdad.** Vive en un servidor que se cobra cada día y piensa con un modelo que cobra por llamada. Si no paga en 14 días, se acabó.
- **Bolsa real, disfrazada.** Precios desde 2004 con los nombres y los años cambiados, para que no pueda recordar lo que pasó.
- **Nadie se lo cuenta.** La IA no sabe que está en una simulación.

Y tú lo ves todo desde fuera: el saldo, los días que le quedan, lo que compra y lo que está pensando.

<p align="center"><img src="docs/panel.webp" alt="El panel: cada punto gris es una generación, la línea ámbar es la campeona, y debajo están sus vidas y sus compras"></p>
<p align="center"><sub>Cada punto es una generación. Pulsas una vida y ves todas sus compras y ventas.</sub></p>

## Lo que ha salido

Además de meter a un modelo de lenguaje en ese mundo, se entrenan cerebros más pequeños que viven miles de vidas de seis meses. Esto es lo que hicieron en semestres de 2005 a 2026, con los mismos costes que el índice:

| Estrategia | Semestres en que gana al índice | Examen 2022-2026 |
|---|---|---|
| Momentum, reglas fijas y sin IA | **27 de 43** | 4 de 9 |
| 75 % índice + momentum | 25 de 43 | 5 de 9 |
| IA evolucionada | 9 de 22 | 4 de 9 |
| Reglas + IA | 10 de 22 | 3 de 9 |

**Ninguna IA gana al índice de forma fiable.** Lo que parecía ventaja era arriesgar más en años buenos, o suerte. El momentum tiene mejor historial, pero su cifra está inflada: elige entre las empresas que hoy siguen siendo grandes.

Y con 50 € no se sobrevive, se invierta como se invierta: el servidor cuesta unos 72 € al año.

[Cada ejecución, con sus parámetros y sus fallos](training/RESULTADOS.md).

## Probarlo

Necesitas Python 3.13, Node 20 y Docker Desktop. Para entrenar, una tarjeta NVIDIA.

```bash
git clone https://github.com/VortexJer/ECONOSIM.git
cd ECONOSIM
pip install -r requirements.txt requests numpy pandas
python scripts/fetch_market.py       # precios de bolsa
python scripts/fetch_rates.py        # tipos de interés y volatilidad
```

**Poner a la IA en su mundo** (la clave del modelo va en `.env`):

```bash
cd sandbox
ECONOSIM_SPEED=60 docker compose up -d --build     # un minuto real = una hora suya
```

**Mirar desde el panel:**

```bash
cd panel
npm install
npm start
```

De fábrica solo puede invertir. `python scripts/modo.py completo` abre también la tienda, los anuncios, los dominios y el correo.

También hay un modo `--live`: entran datos reales, pero ninguna orden sale.

## Preguntas

<details><summary><b>¿Se puede perder dinero de verdad?</b></summary><br>

No. Ninguna orden sale del simulador. En el modo `--live` entran precios reales, pero todo lo que hace la IA se queda dentro.

</details>

<details><summary><b>Si nadie sobrevive, ¿para qué sirve?</b></summary><br>

Para medir. Todas las vidas pagan lo mismo, así que se puede ver quién gasta mejor sus 50 €. Y con más capital, el coste fijo deja de decidirlo todo y se ve si la estrategia vale algo.

</details>

<details><summary><b>¿Por qué disfrazar la bolsa?</b></summary><br>

Un modelo de lenguaje ha leído qué pasó en 2008 y en 2020. Si ve «NVIDIA, 2023» no está invirtiendo, está recordando.

</details>

<details><summary><b>¿Los resultados de los más pequeños cuentan como «IA»?</b></summary><br>

Son programas pequeños que aprenden por evolución, no modelos de lenguaje. Al no pagar por cada pensamiento, pueden vivir miles de vidas.

</details>

## Más

- [Cómo funciona cada pieza y cómo se entrena](docs/como-funciona.md)
- [Resultados de cada ejecución](training/RESULTADOS.md)
- [El diseño](PROYECTO.md) y [las decisiones de cada fase](PLAN.md)

No es consejo financiero.
