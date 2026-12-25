# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 20:52 (hora de Ciudad de México).

## Último pronóstico: 24/12 20:52 a 21:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.4 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 19-21 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 116 Londres-Roma | 1 / 23 | 0.51 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 3 / 22 | 0.16 | 0.00 | 1-5 |
| 048 Independencia - Azueta | 2 / 10 | 0.15 | 0.00 | 1-5 |
| 555 Ribera de San Cosme - Insurg | 28 / 34 | 0.00 | 0.15 | 26-33 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.12 | 0.00 | 1-5 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.08 | 10-14 |
| 026 Reforma - Versalles | 4 / 14 | 0.05 | 0.00 | 2-6 |
| 259 Tómas Alva Edison-Ponciano A | 3 / 25 | 0.04 | 0.00 | 2-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (21/21) a 116 (1/23)
2. Llevar **9 bicis** de 086 (15/15) a 020 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2701 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.182 | 0.108 |
| Persistencia | 0.176 | 0.094 |
| Persistencia 0/1 | 0.176 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
