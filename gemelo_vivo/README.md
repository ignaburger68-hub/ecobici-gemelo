# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 20:25 (hora de Ciudad de México).

## Último pronóstico: 20/12 20:25 a 21:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.5 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.98 | 27-33 |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.97 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.64 | 27-31 |
| 026 Reforma - Versalles | 13 / 15 | 0.00 | 0.63 | 9-15 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.62 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 17 / 19 | 0.00 | 0.38 | 15-19 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.26 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.26 | 0.00 | 1-5 |
| 008 Reforma - General Prim | 4 / 12 | 0.24 | 0.06 | 1-9 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (33/33) a 112 (0/20)
2. Llevar **6 bicis** de 026 (13/15) a 012 (1/12)
3. Llevar **6 bicis** de 118 (17/17) a 115 (5/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2415 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
