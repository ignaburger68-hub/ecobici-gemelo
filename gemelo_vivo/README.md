# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 08:33 (hora de Ciudad de México).

## Último pronóstico: 01/12 08:33 a 09:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.8 °C** · sin lluvia · viento 0 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 0 / 16 | 1.00 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 1.00 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 0 / 31 | 1.00 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 24 | 0.99 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 0.99 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 25 / 30 | 0.00 | 0.96 | 28-30 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.94 | 13-18 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.82 | 0.01 | 0-8 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (25/30) a 259 (1/24)
2. Llevar **14 bicis** de 118 (17/18) a 086 (0/16)
3. Llevar **13 bicis** de 010 (17/27) a 450 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1019 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.234 | 0.082 |
| Persistencia | 0.237 | 0.059 |
| Persistencia 0/1 | 0.237 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
