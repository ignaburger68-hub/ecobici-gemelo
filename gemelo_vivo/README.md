# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 21:22 (hora de Ciudad de México).

## Último pronóstico: 24/12 21:22 a 22:22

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
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 19-21 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.40 | 10-15 |
| 555 Ribera de San Cosme - Insurg | 28 / 34 | 0.00 | 0.14 | 26-33 |
| 020 Reforma- Río Támesis | 3 / 22 | 0.11 | 0.00 | 1-5 |
| 048 Independencia - Azueta | 2 / 10 | 0.10 | 0.00 | 1-5 |
| 098 Emilio Dondé-Av. Balderas | 2 / 27 | 0.10 | 0.00 | 1-5 |
| 026 Reforma - Versalles | 3 / 14 | 0.09 | 0.00 | 1-5 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.08 | 0.00 | 1-5 |
| 116 Londres-Roma | 3 / 23 | 0.06 | 0.00 | 1-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.04 | 0.00 | 2-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (21/21) a 020 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2703 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
