# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 10:19 (hora de Ciudad de México).

## Último pronóstico: 28/12 10:19 a 11:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 0.99 | 4-9 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 16 | 0.64 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.46 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.36 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 3 / 24 | 0.30 | 0.00 | 0-8 |
| 112 Av. Morelos-Abraham González | 4 / 23 | 0.22 | 0.00 | 1-8 |
| 098 Emilio Dondé-Av. Balderas | 25 / 30 | 0.00 | 0.17 | 23-30 |
| 118 Liverpool-Dinamarca | 12 / 18 | 0.00 | 0.12 | 10-17 |
| 113 General Prim-Versalles | 9 / 15 | 0.00 | 0.10 | 7-14 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (9/9) a 086 (0/17)
2. Llevar **7 bicis** de 098 (25/30) a 008 (1/16)
3. Llevar **6 bicis** de 118 (12/18) a 256 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2941 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
