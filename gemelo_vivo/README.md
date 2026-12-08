# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 19:24 (hora de Ciudad de México).

## Último pronóstico: 07/12 19:24 a 20:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.7 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.78** y las **devoluciones por 0.82** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 0.99 | 25-32 |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 0.98 | 18-29 |
| 010 Reforma - Ramírez | 0 / 23 | 0.98 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 9 / 9 | 0.09 | 0.97 | 3-9 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.96 | 14-18 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.94 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 3 / 28 | 0.80 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.53 | 0.00 | 1-10 |
| 119 Turín-Abraham González | 3 / 22 | 0.48 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 3 / 14 | 0.41 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 555 (32/32) a 114 (1/19)
2. Llevar **13 bicis** de 260 (17/18) a 117 (3/28)
3. Llevar **14 bicis** de 029 (30/30) a 010 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1494 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
