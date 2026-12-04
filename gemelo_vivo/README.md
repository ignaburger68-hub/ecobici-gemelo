# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 11:58 (hora de Ciudad de México).

## Último pronóstico: 04/12 11:58 a 12:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.99 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 17 / 17 | 0.00 | 0.99 | 13-17 |
| 116 Londres-Roma | 18 / 18 | 0.00 | 0.99 | 15-18 |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 0.98 | 7-11 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.97 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.97 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.83 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.77 | 11-18 |
| 117 Londres-Nápoles | 24 / 26 | 0.00 | 0.69 | 20-26 |
| 115 Roma-Dinamarca | 22 / 23 | 0.00 | 0.67 | 15-23 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (18/18) a 012 (0/14)
2. Llevar **11 bicis** de 114 (17/17) a 041 (0/28)
3. Llevar **7 bicis** de 113 (11/11) a 256 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1247 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.220 | 0.093 |
| Persistencia | 0.223 | 0.077 |
| Persistencia 0/1 | 0.223 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
