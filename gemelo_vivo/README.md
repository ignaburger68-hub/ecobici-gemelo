# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 21:44 (hora de Ciudad de México).

## Último pronóstico: 27/12 21:44 a 22:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.81 | 29-32 |
| 008 Reforma - General Prim | 1 / 16 | 0.63 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.46 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 17 / 20 | 0.00 | 0.36 | 14-20 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.31 | 6-10 |
| 085 Rosas Moreno - Sullivan | 2 / 11 | 0.11 | 0.00 | 1-5 |
| 260 Av. Juárez-Balderas | 17 / 21 | 0.00 | 0.10 | 15-20 |
| 010 Reforma - Ramírez | 4 / 24 | 0.07 | 0.00 | 1-7 |
| 112 Av. Morelos-Abraham González | 18 / 23 | 0.00 | 0.04 | 17-21 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (31/32) a 115 (0/24)
2. Llevar **8 bicis** de 041 (17/20) a 008 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2917 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
