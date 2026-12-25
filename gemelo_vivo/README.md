# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 13:43 (hora de Ciudad de México).

## Último pronóstico: 25/12 13:43 a 14:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · lluvia 0.1 mm/h · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.69** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.945 | 0.967 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 1.00 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.99 | 30-34 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.63 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 9 | 0.37 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.23 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 3 / 28 | 0.16 | 0.00 | 1-5 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.12 | 0.00 | 1-6 |
| 041 Reforma - Av. de la Repúblic | 5 / 30 | 0.10 | 0.00 | 1-7 |
| 003 Reforma - Insurgentes | 21 / 25 | 0.00 | 0.08 | 18-24 |
| 086 Sullivan-Insurgentes | 10 / 15 | 0.00 | 0.04 | 7-13 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 555 (34/34) a 114 (0/23)
2. Llevar **6 bicis** de 003 (21/25) a 085 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2742 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
