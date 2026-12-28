# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 11:30 (hora de Ciudad de México).

## Último pronóstico: 28/12 11:30 a 12:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 1 / 28 | 0.87 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.72 | 26-30 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.69 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 28 | 0.65 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.64 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 3 / 11 | 0.49 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.48 | 13-19 |
| 048 Independencia - Azueta | 8 / 10 | 0.03 | 0.40 | 3-10 |
| 041 Reforma - Av. de la Repúblic | 4 / 26 | 0.32 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 098 (29/30) a 270 (1/28)
2. Llevar **8 bicis** de 118 (18/19) a 008 (0/16)
3. Llevar **9 bicis** de 117 (20/31) a 086 (2/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2946 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
