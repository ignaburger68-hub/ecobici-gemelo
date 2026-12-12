# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 20:54 (hora de Ciudad de México).

## Último pronóstico: 11/12 20:54 a 21:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 8-10 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 1.00 | 30-34 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 0.99 | 27-29 |
| 256 Gómez Farías-Sadi Carnot | 19 / 19 | 0.00 | 0.96 | 14-19 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.96 | 18-20 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.87 | 11-16 |
| 119 Turín-Abraham González | 25 / 27 | 0.00 | 0.67 | 23-27 |
| 270 De la República-Ponciano Arr | 27 / 30 | 0.00 | 0.65 | 24-30 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 27 | 0.00 | 0.64 | 23-27 |
| 116 Londres-Roma | 19 / 23 | 0.00 | 0.45 | 16-23 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (19/20) a 115 (5/24)
2. Llevar **11 bicis** de 029 (34/34) a 118 (3/19)
3. Llevar **8 bicis** de 048 (10/10) a 117 (4/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1787 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
