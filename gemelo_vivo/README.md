# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 17:42 (hora de Ciudad de México).

## Último pronóstico: 07/12 17:41 a 18:41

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
| 115 Roma-Dinamarca | 3 / 23 | 0.98 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 0.98 | 5-9 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.01 | 0.96 | 6-15 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.95 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 17 / 19 | 0.00 | 0.95 | 14-19 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.87 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.85 | 0.00 | 0-4 |
| 116 Londres-Roma | 20 / 22 | 0.00 | 0.69 | 10-21 |
| 010 Reforma - Ramírez | 3 / 25 | 0.67 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.60 | 0.00 | 0-10 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (17/19) a 115 (3/23)
2. Llevar **9 bicis** de 118 (17/17) a 012 (2/15)
3. Llevar **6 bicis** de 048 (9/9) a 085 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1487 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
