# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 17:58 (hora de Ciudad de México).

## Último pronóstico: 07/12 17:58 a 18:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.99 | 17-19 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.01 | 0.96 | 6-16 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.04 | 0.94 | 4-15 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.93 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.92 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 1 / 24 | 0.89 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.85 | 0.00 | 0-5 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.82 | 12-22 |
| 115 Roma-Dinamarca | 5 / 23 | 0.71 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 3 / 14 | 0.70 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (18/19) a 115 (5/23)
2. Llevar **10 bicis** de 116 (21/22) a 012 (2/15)
3. Llevar **7 bicis** de 086 (16/16) a 010 (1/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1488 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.094 |
| Persistencia | 0.218 | 0.079 |
| Persistencia 0/1 | 0.218 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
