# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 06:17 (hora de Ciudad de México).

## Último pronóstico: 08/12 06:16 a 07:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.98 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 0 / 29 | 0.98 | 0.00 | 1-10 |
| 118 Liverpool-Dinamarca | 0 / 15 | 0.96 | 0.07 | 3-13 |
| 116 Londres-Roma | 1 / 22 | 0.61 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 8 / 9 | 0.01 | 0.49 | 4-9 |
| 114 Lucerna-Abraham González | 3 / 18 | 0.43 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 9 / 12 | 0.00 | 0.43 | 7-12 |
| 020 Reforma- Río Támesis | 2 / 18 | 0.38 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.23 | 23-29 |
| 115 Roma-Dinamarca | 2 / 23 | 0.14 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 085 (9/12) a 041 (0/29)
2. Llevar **3 bicis** de 048 (8/9) a 117 (0/29)
3. Llevar **6 bicis** de 098 (29/30) a 116 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1513 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.215 | 0.094 |
| Persistencia | 0.216 | 0.079 |
| Persistencia 0/1 | 0.216 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
