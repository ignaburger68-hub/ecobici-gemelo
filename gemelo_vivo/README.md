# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 15:12 (hora de Ciudad de México).

## Último pronóstico: 21/12 15:12 a 16:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 19 | 0.98 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.94 | 6-12 |
| 270 De la República-Ponciano Arr | 2 / 27 | 0.82 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 2 / 15 | 0.75 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.73 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 2 / 16 | 0.72 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 4 / 26 | 0.68 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 3 / 12 | 0.52 | 0.01 | 0-7 |
| 085 Rosas Moreno - Sullivan | 4 / 14 | 0.50 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 3 / 19 | 0.44 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 113 (12/12) a 114 (0/19)
2. Llevar **11 bicis** de 029 (20/29) a 270 (2/27)
3. Llevar **12 bicis** de 117 (24/31) a 010 (4/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2464 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
