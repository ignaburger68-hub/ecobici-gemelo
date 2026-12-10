# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 09:12 (hora de Ciudad de México).

## Último pronóstico: 10/12 09:11 a 10:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 12-15 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 16-19 |
| 115 Roma-Dinamarca | 25 / 26 | 0.00 | 0.98 | 23-26 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.98 | 14-17 |
| 112 Av. Morelos-Abraham González | 0 / 19 | 0.95 | 0.00 | 0-8 |
| 114 Lucerna-Abraham González | 17 / 23 | 0.00 | 0.90 | 21-23 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.90 | 0.00 | 0-5 |
| 116 Londres-Roma | 0 / 8 | 0.70 | 0.89 | 7-8 |
| 117 Londres-Nápoles | 23 / 31 | 0.00 | 0.89 | 28-31 |
| 119 Turín-Abraham González | 0 / 15 | 0.84 | 0.04 | 3-12 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (15/15) a 086 (2/15)
2. Llevar **20 bicis** de 117 (23/31) a 555 (1/32)
3. Llevar **14 bicis** de 114 (17/23) a 256 (2/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1667 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
