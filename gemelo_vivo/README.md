# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 20:40 (hora de Ciudad de México).

## Último pronóstico: 11/12 20:40 a 21:40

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
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 1.00 | 11-16 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.92 | 7-10 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.91 | 30-34 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.87 | 18-21 |
| 270 De la República-Ponciano Arr | 29 / 32 | 0.00 | 0.75 | 26-32 |
| 115 Roma-Dinamarca | 1 / 23 | 0.72 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.71 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 26 / 27 | 0.00 | 0.70 | 21-27 |
| 116 Londres-Roma | 19 / 22 | 0.00 | 0.69 | 16-22 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (33/34) a 115 (1/23)
2. Llevar **12 bicis** de 260 (19/21) a 118 (1/19)
3. Llevar **10 bicis** de 086 (16/16) a 117 (5/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1786 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
