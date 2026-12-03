# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 14:18 (hora de Ciudad de México).

## Último pronóstico: 03/12 14:18 a 15:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 1.00 | 10-15 |
| 008 Reforma - General Prim | 15 / 15 | 0.00 | 0.99 | 9-15 |
| 107-108 Tolsa-Balderas | 4 / 4 | 0.51 | 0.98 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 28 / 28 | 0.00 | 0.98 | 23-28 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.98 | 0.00 | 2-13 |
| 119 Turín-Abraham González | 23 / 25 | 0.00 | 0.95 | 21-25 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.00 | 0.94 | 7-13 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.93 | 26-32 |
| 117 Londres-Nápoles | 27 / 28 | 0.00 | 0.91 | 23-28 |
| 116 Londres-Roma | 15 / 17 | 0.00 | 0.81 | 12-17 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 119 (23/25) a 041 (0/30)
2. Llevar **13 bicis** de 029 (31/32) a 256 (2/21)
3. Llevar **10 bicis** de 026 (15/15) a 255 (2/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1185 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.040 |
| Sin resincronizar | 0.228 | 0.088 |
| Persistencia | 0.233 | 0.070 |
| Persistencia 0/1 | 0.233 | 0.070 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
