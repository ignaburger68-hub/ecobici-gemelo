# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 10:51 (hora de Ciudad de México).

## Último pronóstico: 10/12 10:51 a 11:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.99 | 30-35 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.99 | 17-22 |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.98 | 25-31 |
| 008 Reforma - General Prim | 14 / 14 | 0.00 | 0.98 | 9-14 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.98 | 18-23 |
| 119 Turín-Abraham González | 27 / 28 | 0.00 | 0.86 | 22-28 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.82 | 13-19 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 116 (22/22) a 041 (0/31)
2. Llevar **7 bicis** de 031 (35/35) a 048 (0/10)
3. Llevar **9 bicis** de 113 (14/14) a 256 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1674 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.211 | 0.095 |
| Persistencia | 0.209 | 0.083 |
| Persistencia 0/1 | 0.209 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
