# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 10:05 (hora de Ciudad de México).

## Último pronóstico: 28/12 10:05 a 11:05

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
| 086 Sullivan-Insurgentes | 0 / 17 | 0.96 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.82 | 7-11 |
| 008 Reforma - General Prim | 1 / 16 | 0.69 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 2 / 28 | 0.37 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 3 / 22 | 0.33 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 10 / 13 | 0.00 | 0.32 | 7-13 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.25 | 0.00 | 1-8 |
| 113 General Prim-Versalles | 10 / 15 | 0.00 | 0.23 | 8-15 |
| 098 Emilio Dondé-Av. Balderas | 26 / 30 | 0.00 | 0.20 | 24-30 |
| 118 Liverpool-Dinamarca | 13 / 19 | 0.00 | 0.14 | 11-18 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (10/11) a 086 (0/17)
2. Llevar **5 bicis** de 085 (10/13) a 008 (1/16)
3. Llevar **5 bicis** de 113 (10/15) a 256 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2940 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
