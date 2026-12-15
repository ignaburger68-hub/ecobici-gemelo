# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 10:31 (hora de Ciudad de México).

## Último pronóstico: 15/12 10:31 a 11:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 117 Londres-Nápoles | 28 / 28 | 0.00 | 0.99 | 25-28 |
| 020 Reforma- Río Támesis | 19 / 19 | 0.00 | 0.99 | 16-19 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 26 / 26 | 0.00 | 0.98 | 22-26 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 27 | 0.97 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 35 / 37 | 0.00 | 0.91 | 33-37 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.88 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.86 | 9-13 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 117 (28/28) a 041 (0/28)
2. Llevar **13 bicis** de 031 (35/37) a 256 (1/22)
3. Llevar **9 bicis** de 026 (14/14) a 260 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2016 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
