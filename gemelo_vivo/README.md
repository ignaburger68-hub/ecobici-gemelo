# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 06:02 (hora de Ciudad de México).

## Último pronóstico: 08/12 06:02 a 07:02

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
| 116 Londres-Roma | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 0 / 15 | 0.96 | 0.01 | 2-9 |
| 117 Londres-Nápoles | 0 / 29 | 0.95 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 31 / 32 | 0.00 | 0.68 | 16-29 |
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.58 | 5-9 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.55 | 0.00 | 1-7 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.45 | 13-20 |
| 085 Rosas Moreno - Sullivan | 8 / 12 | 0.00 | 0.29 | 7-12 |
| 114 Lucerna-Abraham González | 3 / 18 | 0.28 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 1 / 23 | 0.23 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 555 (31/32) a 116 (0/22)
2. Llevar **4 bicis** de 048 (8/9) a 041 (1/30)
3. Llevar **5 bicis** de 085 (8/12) a 117 (0/29)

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
