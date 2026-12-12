# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 05:49 (hora de Ciudad de México).

## Último pronóstico: 11/12 21:08 a 22:08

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
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.99 | 29-34 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 0.99 | 27-29 |
| 116 Londres-Roma | 23 / 23 | 0.00 | 0.99 | 17-23 |
| 115 Roma-Dinamarca | 1 / 23 | 0.90 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.87 | 17-20 |
| 031 Hamburgo - Insurgentes | 2 / 36 | 0.74 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 25 / 27 | 0.00 | 0.63 | 23-27 |
| 117 Londres-Nápoles | 2 / 30 | 0.62 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 27 | 0.00 | 0.61 | 24-27 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.59 | 6-10 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (34/34) a 115 (1/23)
2. Llevar **13 bicis** de 260 (19/20) a 031 (2/36)
3. Llevar **11 bicis** de 116 (23/23) a 117 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1788 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
