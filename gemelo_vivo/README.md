# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 17:33 (hora de Ciudad de México).

## Último pronóstico: 30/12 17:33 a 18:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 30 / 31 | 0.00 | 0.96 | 28-31 |
| 115 Roma-Dinamarca | 1 / 23 | 0.85 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 13 / 16 | 0.00 | 0.71 | 11-16 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.66 | 0.00 | 0-8 |
| 031 Hamburgo - Insurgentes | 31 / 35 | 0.00 | 0.61 | 26-35 |
| 260 Av. Juárez-Balderas | 13 / 19 | 0.00 | 0.42 | 10-19 |
| 112 Av. Morelos-Abraham González | 3 / 22 | 0.41 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 3 / 15 | 0.36 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 4 / 27 | 0.36 | 0.00 | 0-10 |
| 114 Lucerna-Abraham González | 21 / 23 | 0.00 | 0.36 | 14-22 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (30/31) a 115 (1/23)
2. Llevar **8 bicis** de 086 (13/16) a 256 (1/23)
3. Llevar **11 bicis** de 031 (31/35) a 041 (4/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3114 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
