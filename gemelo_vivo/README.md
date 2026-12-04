# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 14:21 (hora de Ciudad de México).

## Último pronóstico: 04/12 14:21 a 15:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 12 / 12 | 0.03 | 0.99 | 4-12 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.99 | 0.00 | 0-4 |
| 116 Londres-Roma | 17 / 17 | 0.00 | 0.97 | 10-17 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.97 | 24-30 |
| 113 General Prim-Versalles | 12 / 13 | 0.01 | 0.91 | 6-13 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.89 | 0.00 | 1-10 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.85 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 25 / 26 | 0.00 | 0.82 | 20-26 |
| 114 Lucerna-Abraham González | 16 / 17 | 0.00 | 0.73 | 9-16 |
| 031 Hamburgo - Insurgentes | 28 / 31 | 0.00 | 0.69 | 22-30 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (17/17) a 256 (2/19)
2. Llevar **14 bicis** de 031 (28/31) a 041 (1/29)
3. Llevar **7 bicis** de 026 (12/12) a 263 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1257 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.044 |
| Sin resincronizar | 0.220 | 0.093 |
| Persistencia | 0.222 | 0.077 |
| Persistencia 0/1 | 0.222 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
