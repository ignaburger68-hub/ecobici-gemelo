# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 10:33 (hora de Ciudad de México).

## Último pronóstico: 28/12 10:33 a 11:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.2 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.98 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.74 | 4-10 |
| 003 Reforma - Insurgentes | 1 / 25 | 0.67 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 16 | 0.62 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.58 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 27 / 30 | 0.00 | 0.41 | 25-30 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.39 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 4 / 28 | 0.23 | 0.00 | 1-9 |
| 113 General Prim-Versalles | 9 / 14 | 0.00 | 0.14 | 6-13 |
| 010 Reforma - Ramírez | 6 / 24 | 0.11 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **4 bicis** de 048 (9/10) a 086 (0/17)
2. Llevar **11 bicis** de 098 (27/30) a 256 (2/22)
3. Llevar **6 bicis** de 118 (12/19) a 003 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2942 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
