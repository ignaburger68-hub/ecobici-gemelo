# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 15:59 (hora de Ciudad de México).

## Último pronóstico: 02/12 15:59 a 16:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 107-108 Tolsa-Balderas | 4 / 4 | 0.66 | 0.99 | 1-4 |
| 114 Lucerna-Abraham González | 19 / 19 | 0.00 | 0.99 | 16-19 |
| 031 Hamburgo - Insurgentes | 28 / 29 | 0.00 | 0.98 | 25-29 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.95 | 10-14 |
| 115 Roma-Dinamarca | 19 / 20 | 0.00 | 0.94 | 15-20 |
| 086 Sullivan-Insurgentes | 10 / 14 | 0.00 | 0.84 | 10-14 |
| 048 Independencia - Azueta | 7 / 9 | 0.01 | 0.81 | 5-9 |
| 119 Turín-Abraham González | 12 / 18 | 0.00 | 0.68 | 13-18 |
| 026 Reforma - Versalles | 2 / 11 | 0.67 | 0.03 | 0-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 031 (28/29) a 003 (4/26)
2. Llevar **14 bicis** de 114 (19/19) a 263 (2/26)
3. Llevar **8 bicis** de 116 (20/20) a 118 (3/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1121 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.037 |
| Sin resincronizar | 0.239 | 0.083 |
| Persistencia | 0.241 | 0.061 |
| Persistencia 0/1 | 0.241 | 0.061 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
