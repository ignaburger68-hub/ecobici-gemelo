# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 12:16 (hora de Ciudad de México).

## Último pronóstico: 25/12 12:16 a 13:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.78** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 1.00 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 0 / 10 | 0.98 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.76 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.62 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.51 | 10-15 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.26 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.12 | 10-14 |
| 107-108 Tolsa-Balderas | 4 / 56 | 0.08 | 0.00 | 2-7 |
| 020 Reforma- Río Támesis | 4 / 21 | 0.07 | 0.00 | 1-6 |
| 118 Liverpool-Dinamarca | 5 / 18 | 0.05 | 0.00 | 2-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 086 (14/15) a 041 (0/30)
2. Llevar **5 bicis** de 012 (12/15) a 048 (0/10)
3. Llevar **6 bicis** de 555 (29/34) a 085 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2736 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.173 | 0.093 |
| Persistencia 0/1 | 0.173 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
