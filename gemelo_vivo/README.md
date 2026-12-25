# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 22:05 (hora de Ciudad de México).

## Último pronóstico: 24/12 22:05 a 23:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.8 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.79 | 12-15 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.69 | 18-21 |
| 555 Ribera de San Cosme - Insurg | 30 / 34 | 0.00 | 0.25 | 28-34 |
| 026 Reforma - Versalles | 3 / 14 | 0.10 | 0.00 | 1-4 |
| 020 Reforma- Río Támesis | 3 / 22 | 0.10 | 0.00 | 1-4 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.03 | 0.00 | 3-8 |
| 098 Emilio Dondé-Av. Balderas | 3 / 28 | 0.02 | 0.00 | 2-5 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.02 | 10-13 |
| 116 Londres-Roma | 4 / 23 | 0.02 | 0.00 | 2-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 086 (14/15) a 048 (0/10)
2. Llevar **7 bicis** de 260 (20/21) a 026 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2706 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.182 | 0.108 |
| Persistencia | 0.175 | 0.094 |
| Persistencia 0/1 | 0.175 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
