# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 10:17 (hora de Ciudad de México).

## Último pronóstico: 15/12 10:17 a 11:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 031 Hamburgo - Insurgentes | 37 / 37 | 0.00 | 0.99 | 34-37 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.98 | 13-17 |
| 115 Roma-Dinamarca | 26 / 26 | 0.00 | 0.98 | 21-26 |
| 020 Reforma- Río Támesis | 19 / 19 | 0.00 | 0.97 | 15-19 |
| 117 Londres-Nápoles | 29 / 29 | 0.00 | 0.97 | 24-29 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.96 | 0.01 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.85 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.84 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 031 (37/37) a 041 (1/28)
2. Llevar **17 bicis** de 117 (29/29) a 270 (1/32)
3. Llevar **9 bicis** de 026 (14/14) a 256 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2015 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
