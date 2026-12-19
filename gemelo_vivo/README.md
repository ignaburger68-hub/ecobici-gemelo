# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 17:18 (hora de Ciudad de México).

## Último pronóstico: 19/12 17:18 a 18:18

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
| 010 Reforma - Ramírez | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 20 / 20 | 0.00 | 0.98 | 14-20 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.97 | 15-22 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.96 | 9-15 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.95 | 10-15 |
| 008 Reforma - General Prim | 3 / 17 | 0.49 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.49 | 19-28 |
| 270 De la República-Ponciano Arr | 30 / 32 | 0.00 | 0.44 | 15-29 |
| 085 Rosas Moreno - Sullivan | 10 / 12 | 0.01 | 0.44 | 5-12 |
| 555 Ribera de San Cosme - Insurg | 32 / 35 | 0.00 | 0.41 | 23-34 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 116 (22/22) a 010 (0/24)
2. Llevar **10 bicis** de 114 (20/20) a 041 (5/29)
3. Llevar **7 bicis** de 113 (15/15) a 008 (3/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2331 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
