# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 12:13 (hora de Ciudad de México).

## Último pronóstico: 04/12 12:12 a 13:12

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
| 116 Londres-Roma | 18 / 18 | 0.00 | 1.00 | 14-18 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 0.98 | 7-11 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.98 | 7-12 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.98 | 10-17 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.97 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.84 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 16 / 17 | 0.00 | 0.81 | 13-17 |
| 119 Turín-Abraham González | 22 / 23 | 0.00 | 0.77 | 16-23 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (18/18) a 012 (0/14)
2. Llevar **6 bicis** de 113 (11/11) a 041 (0/29)
3. Llevar **10 bicis** de 119 (22/23) a 256 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1248 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
