# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 16:45 (hora de Ciudad de México).

## Último pronóstico: 22/12 16:45 a 17:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.6 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 22 | 0.99 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.96 | 7-14 |
| 010 Reforma - Ramírez | 1 / 24 | 0.95 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.93 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 12 / 16 | 0.00 | 0.81 | 10-16 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.81 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 3 / 32 | 0.80 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 8 / 9 | 0.07 | 0.74 | 3-9 |
| 008 Reforma - General Prim | 2 / 14 | 0.74 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 13 / 18 | 0.00 | 0.71 | 13-18 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (12/16) a 010 (1/24)
2. Llevar **10 bicis** de 260 (13/18) a 041 (3/32)
3. Llevar **13 bicis** de 119 (25/27) a 255 (1/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2541 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
