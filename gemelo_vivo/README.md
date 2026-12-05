# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 10:32 (hora de Ciudad de México).

## Último pronóstico: 05/12 10:32 a 11:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.0 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.94 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.92 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 25 | 0.90 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 1 / 24 | 0.90 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.83 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.82 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.81 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.66 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 107-108 (21/22) a 041 (2/31)
2. Llevar **16 bicis** de 450 (29/31) a 010 (1/25)
3. Llevar **11 bicis** de 555 (26/35) a 115 (0/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1313 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
