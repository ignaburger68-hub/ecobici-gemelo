# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 21:30 (hora de Ciudad de México).

## Último pronóstico: 04/12 21:30 a 22:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 12 / 12 | 0.00 | 0.98 | 8-12 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.93 | 28-30 |
| 010 Reforma - Ramírez | 1 / 26 | 0.88 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 21 / 22 | 0.00 | 0.85 | 19-22 |
| 115 Roma-Dinamarca | 1 / 27 | 0.82 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.76 | 0.00 | 1-7 |
| 086 Sullivan-Insurgentes | 12 / 16 | 0.00 | 0.66 | 11-16 |
| 114 Lucerna-Abraham González | 19 / 21 | 0.00 | 0.60 | 17-21 |
| 260 Av. Juárez-Balderas | 16 / 20 | 0.00 | 0.58 | 13-20 |
| 116 Londres-Roma | 15 / 19 | 0.00 | 0.46 | 12-19 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 098 (29/30) a 010 (1/26)
2. Llevar **8 bicis** de 086 (12/16) a 115 (1/27)
3. Llevar **7 bicis** de 112 (21/22) a 085 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1287 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.219 | 0.096 |
| Persistencia | 0.221 | 0.079 |
| Persistencia 0/1 | 0.221 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
