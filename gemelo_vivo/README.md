# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 18:13 (hora de Ciudad de México).

## Último pronóstico: 07/12 18:13 a 19:13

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
| 012 Río Lerma - Villalongín | 0 / 15 | 1.00 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 9 | 0.02 | 0.99 | 5-9 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.99 | 18-19 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.96 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.01 | 0.92 | 7-17 |
| 115 Roma-Dinamarca | 3 / 22 | 0.90 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 1 / 24 | 0.88 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 1 / 29 | 0.81 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.79 | 0.00 | 1-11 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.79 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (18/19) a 020 (1/19)
2. Llevar **8 bicis** de 048 (9/9) a 012 (0/15)
3. Llevar **15 bicis** de 107-108 (35/58) a 115 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1489 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
