# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 14:29 (hora de Ciudad de México).

## Último pronóstico: 21/12 14:29 a 15:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 15 | 0.98 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.83 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.83 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 1 / 35 | 0.78 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 11 / 12 | 0.03 | 0.65 | 4-11 |
| 008 Reforma - General Prim | 3 / 16 | 0.63 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 3 / 12 | 0.58 | 0.01 | 0-6 |
| 114 Lucerna-Abraham González | 4 / 19 | 0.57 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 3 / 27 | 0.55 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (19/30) a 010 (0/25)
2. Llevar **12 bicis** de 117 (19/31) a 041 (1/32)
3. Llevar **5 bicis** de 113 (11/12) a 026 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2461 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
