# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 21:15 (hora de Ciudad de México).

## Último pronóstico: 04/12 21:15 a 22:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.5 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.96 | 9-14 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.89 | 28-30 |
| 115 Roma-Dinamarca | 1 / 27 | 0.89 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.63 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 20 / 22 | 0.00 | 0.61 | 18-22 |
| 114 Lucerna-Abraham González | 20 / 22 | 0.00 | 0.56 | 18-22 |
| 260 Av. Juárez-Balderas | 15 / 20 | 0.00 | 0.50 | 14-20 |
| 010 Reforma - Ramírez | 4 / 27 | 0.43 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 2 / 15 | 0.40 | 0.00 | 0-6 |
| 116 Londres-Roma | 17 / 22 | 0.00 | 0.26 | 15-22 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 098 (29/30) a 115 (1/27)
2. Llevar **10 bicis** de 260 (15/20) a 010 (4/27)
3. Llevar **6 bicis** de 112 (20/22) a 085 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1286 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
