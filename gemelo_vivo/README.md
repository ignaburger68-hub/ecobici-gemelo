# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 11:51 (hora de Ciudad de México).

## Último pronóstico: 14/12 11:51 a 12:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.98 | 0.00 | 0-2 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 26 | 0.98 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.98 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.97 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.86 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.85 | 19-23 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.81 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 23 | 0.81 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.79 | 10-17 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 098 (30/30) a 270 (0/31)
2. Llevar **15 bicis** de 114 (22/23) a 041 (0/28)
3. Llevar **7 bicis** de 118 (16/17) a 259 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1951 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
