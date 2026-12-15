# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 06:58 (hora de Ciudad de México).

## Último pronóstico: 15/12 06:57 a 07:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 21 / 21 | 0.00 | 0.97 | 13-20 |
| 113 General Prim-Versalles | 0 / 14 | 0.97 | 0.01 | 1-8 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.94 | 24-30 |
| 010 Reforma - Ramírez | 22 / 25 | 0.00 | 0.91 | 15-24 |
| 270 De la República-Ponciano Arr | 29 / 31 | 0.00 | 0.71 | 26-31 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.70 | 9-14 |
| 118 Liverpool-Dinamarca | 8 / 17 | 0.00 | 0.56 | 12-17 |
| 008 Reforma - General Prim | 12 / 14 | 0.00 | 0.55 | 10-14 |
| 048 Independencia - Azueta | 5 / 7 | 0.08 | 0.45 | 2-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 010 (22/25) a 114 (0/23)
2. Llevar **7 bicis** de 256 (21/21) a 113 (0/14)
3. Llevar **7 bicis** de 118 (8/17) a 116 (4/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2001 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.200 | 0.101 |
| Persistencia | 0.199 | 0.090 |
| Persistencia 0/1 | 0.199 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
