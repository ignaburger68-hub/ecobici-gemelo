# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 16:07 (hora de Ciudad de México).

## Último pronóstico: 30/12 16:07 a 17:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.99 | 20-23 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.99 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.93 | 26-35 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.75 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 2 / 23 | 0.72 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.58 | 12-19 |
| 260 Av. Juárez-Balderas | 15 / 20 | 0.00 | 0.43 | 12-20 |
| 259 Tómas Alva Edison-Ponciano A | 17 / 22 | 0.00 | 0.39 | 16-22 |
| 117 Londres-Nápoles | 28 / 30 | 0.00 | 0.39 | 21-29 |
| 086 Sullivan-Insurgentes | 3 / 16 | 0.36 | 0.01 | 1-10 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (23/23) a 041 (0/27)
2. Llevar **11 bicis** de 031 (35/35) a 115 (2/23)
3. Llevar **9 bicis** de 260 (15/20) a 256 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3108 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.164 | 0.089 |
| Persistencia 0/1 | 0.164 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
