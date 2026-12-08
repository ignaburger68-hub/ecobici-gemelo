# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 18:55 (hora de Ciudad de México).

## Último pronóstico: 07/12 18:55 a 19:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 25 / 32 | 0.00 | 0.90 | 26-32 |
| 048 Independencia - Azueta | 7 / 9 | 0.02 | 0.82 | 3-9 |
| 260 Av. Juárez-Balderas | 12 / 18 | 0.00 | 0.81 | 14-18 |
| 114 Lucerna-Abraham González | 2 / 19 | 0.73 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 24 | 0.68 | 0.00 | 0-7 |
| 116 Londres-Roma | 20 / 22 | 0.00 | 0.62 | 11-21 |
| 029 Reforma - Bucareli | 21 / 31 | 0.00 | 0.46 | 21-31 |
| 113 General Prim-Versalles | 11 / 13 | 0.05 | 0.42 | 2-12 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (25/32) a 115 (0/22)
2. Llevar **11 bicis** de 260 (12/18) a 086 (0/15)
3. Llevar **6 bicis** de 048 (7/9) a 114 (2/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1492 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
