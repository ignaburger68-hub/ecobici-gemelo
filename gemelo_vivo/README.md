# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 14:34 (hora de Ciudad de México).

## Último pronóstico: 03/12 14:33 a 15:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 8 / 8 | 0.10 | 0.99 | 1-8 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.99 | 8-14 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.98 | 8-14 |
| 008 Reforma - General Prim | 15 / 15 | 0.00 | 0.98 | 9-15 |
| 098 Emilio Dondé-Av. Balderas | 29 / 29 | 0.00 | 0.97 | 24-29 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.96 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 25 / 26 | 0.00 | 0.95 | 22-26 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.94 | 26-33 |
| 116 Londres-Roma | 16 / 17 | 0.00 | 0.87 | 12-17 |
| 117 Londres-Nápoles | 27 / 28 | 0.00 | 0.85 | 22-28 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 119 (25/26) a 256 (2/21)
2. Llevar **14 bicis** de 029 (32/33) a 259 (0/24)
3. Llevar **8 bicis** de 026 (14/14) a 118 (4/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1186 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.041 |
| Sin resincronizar | 0.228 | 0.089 |
| Persistencia | 0.233 | 0.070 |
| Persistencia 0/1 | 0.233 | 0.070 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
