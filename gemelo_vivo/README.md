# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 10:18 (hora de Ciudad de México).

## Último pronóstico: 05/12 10:18 a 11:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.8 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.99 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.99 | 0.00 | 0-6 |
| 119 Turín-Abraham González | 1 / 24 | 0.94 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.93 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 1 / 24 | 0.87 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 16 | 0.86 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 25 | 0.80 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.63 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 3 / 31 | 0.60 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 2 / 18 | 0.59 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 450 (27/31) a 041 (0/31)
2. Llevar **12 bicis** de 107-108 (21/23) a 112 (0/21)
3. Llevar **11 bicis** de 263 (18/29) a 119 (1/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1312 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
