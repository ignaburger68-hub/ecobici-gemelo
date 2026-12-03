# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 14:48 (hora de Ciudad de México).

## Último pronóstico: 03/12 14:48 a 15:48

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
| 107-108 Tolsa-Balderas | 7 / 7 | 0.15 | 0.99 | 2-7 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 28-33 |
| 098 Emilio Dondé-Av. Balderas | 29 / 29 | 0.00 | 0.99 | 24-29 |
| 008 Reforma - General Prim | 15 / 15 | 0.00 | 0.98 | 9-15 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.98 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 22 / 22 | 0.00 | 0.97 | 13-22 |
| 119 Turín-Abraham González | 24 / 25 | 0.00 | 0.95 | 18-25 |
| 003 Reforma - Insurgentes | 28 / 29 | 0.00 | 0.90 | 24-29 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.89 | 7-14 |
| 117 Londres-Nápoles | 26 / 27 | 0.00 | 0.89 | 20-27 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 119 (24/25) a 259 (0/24)
2. Llevar **17 bicis** de 029 (33/33) a 255 (1/31)
3. Llevar **8 bicis** de 086 (11/16) a 256 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1187 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.041 |
| Sin resincronizar | 0.228 | 0.089 |
| Persistencia | 0.233 | 0.071 |
| Persistencia 0/1 | 0.233 | 0.071 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
