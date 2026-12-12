# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 18:32 (hora de Ciudad de México).

## Último pronóstico: 11/12 18:32 a 19:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.5 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 8 / 8 | 0.01 | 0.99 | 5-8 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.99 | 17-20 |
| 112 Av. Morelos-Abraham González | 23 / 23 | 0.00 | 0.98 | 17-23 |
| 008 Reforma - General Prim | 0 / 15 | 0.97 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 12 / 12 | 0.01 | 0.96 | 6-12 |
| 256 Gómez Farías-Sadi Carnot | 20 / 21 | 0.00 | 0.89 | 16-21 |
| 029 Reforma - Bucareli | 28 / 34 | 0.00 | 0.84 | 31-34 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.81 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 26 | 0.00 | 0.73 | 22-26 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.72 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (19/20) a 020 (1/22)
2. Llevar **13 bicis** de 029 (28/34) a 118 (2/19)
3. Llevar **10 bicis** de 256 (20/21) a 008 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1777 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.096 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
