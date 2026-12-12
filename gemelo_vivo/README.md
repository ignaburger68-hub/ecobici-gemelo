# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 18:04 (hora de Ciudad de México).

## Último pronóstico: 11/12 18:04 a 19:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 17-21 |
| 048 Independencia - Azueta | 8 / 8 | 0.02 | 0.99 | 5-8 |
| 112 Av. Morelos-Abraham González | 23 / 23 | 0.00 | 0.97 | 18-23 |
| 008 Reforma - General Prim | 1 / 15 | 0.89 | 0.00 | 0-6 |
| 119 Turín-Abraham González | 21 / 22 | 0.00 | 0.82 | 15-22 |
| 020 Reforma- Río Támesis | 3 / 22 | 0.79 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 10 / 11 | 0.15 | 0.77 | 1-10 |
| 259 Tómas Alva Edison-Ponciano A | 22 / 26 | 0.00 | 0.75 | 23-26 |
| 115 Roma-Dinamarca | 4 / 23 | 0.73 | 0.00 | 0-8 |
| 098 Emilio Dondé-Av. Balderas | 27 / 30 | 0.00 | 0.68 | 25-30 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (21/21) a 115 (4/23)
2. Llevar **12 bicis** de 112 (23/23) a 020 (3/22)
3. Llevar **6 bicis** de 048 (8/8) a 008 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1775 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.203 | 0.096 |
| Persistencia | 0.201 | 0.087 |
| Persistencia 0/1 | 0.201 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
