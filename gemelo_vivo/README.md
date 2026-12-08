# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 20:06 (hora de Ciudad de México).

## Último pronóstico: 07/12 20:06 a 21:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.3 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 18 | 0.98 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 0.97 | 24-32 |
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.91 | 6-9 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.85 | 16-20 |
| 117 Londres-Nápoles | 1 / 29 | 0.81 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 29 / 30 | 0.00 | 0.76 | 25-30 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.67 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 4 / 20 | 0.59 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 15 / 18 | 0.00 | 0.39 | 12-18 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.39 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 555 (32/32) a 020 (0/18)
2. Llevar **13 bicis** de 260 (18/20) a 117 (1/29)
3. Llevar **11 bicis** de 029 (29/30) a 114 (4/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1497 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.216 | 0.094 |
| Persistencia | 0.217 | 0.079 |
| Persistencia 0/1 | 0.217 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
