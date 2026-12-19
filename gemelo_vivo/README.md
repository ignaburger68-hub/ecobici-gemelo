# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 17:04 (hora de Ciudad de México).

## Último pronóstico: 19/12 17:04 a 18:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 24 | 1.00 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.97 | 9-15 |
| 003 Reforma - Insurgentes | 0 / 31 | 0.97 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 0.94 | 19-28 |
| 114 Lucerna-Abraham González | 17 / 18 | 0.00 | 0.78 | 13-18 |
| 048 Independencia - Azueta | 10 / 11 | 0.01 | 0.74 | 5-11 |
| 255 José Rosas Moreno-Guillermo  | 1 / 34 | 0.73 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 28 / 29 | 0.00 | 0.72 | 22-29 |
| 008 Reforma - General Prim | 2 / 17 | 0.68 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 29 | 0.61 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (15/15) a 010 (0/24)
2. Llevar **10 bicis** de 114 (17/18) a 003 (0/31)
3. Llevar **12 bicis** de 119 (28/29) a 041 (3/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2330 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
