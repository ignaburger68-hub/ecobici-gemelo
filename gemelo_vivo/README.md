# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 17:13 (hora de Ciudad de México).

## Último pronóstico: 07/12 17:13 a 18:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 1.00 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.99 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 1 / 23 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.92 | 0.00 | 2-13 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.84 | 10-17 |
| 260 Av. Juárez-Balderas | 12 / 19 | 0.00 | 0.74 | 15-19 |
| 116 Londres-Roma | 18 / 22 | 0.00 | 0.71 | 17-22 |
| 119 Turín-Abraham González | 21 / 23 | 0.00 | 0.67 | 16-23 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.57 | 0.00 | 1-9 |
| 086 Sullivan-Insurgentes | 10 / 16 | 0.01 | 0.53 | 6-16 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 116 (18/22) a 115 (1/23)
2. Llevar **10 bicis** de 260 (12/19) a 012 (0/15)
3. Llevar **9 bicis** de 118 (16/17) a 085 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1485 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
