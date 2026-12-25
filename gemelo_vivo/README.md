# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 15:52 (hora de Ciudad de México).

## Último pronóstico: 25/12 15:52 a 16:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · lluvia 0.1 mm/h · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.87** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.945 | 0.967 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 14 | 1.00 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 0 / 9 | 0.99 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.94 | 25-34 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.86 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 25 | 0.82 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.77 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 2 / 54 | 0.73 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 3 / 29 | 0.54 | 0.00 | 0-4 |
| 116 Londres-Roma | 5 / 21 | 0.25 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 555 (34/34) a 026 (0/14)
2. Llevar **7 bicis** de 012 (12/15) a 041 (1/30)
3. Llevar **12 bicis** de 270 (26/31) a 010 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2751 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.172 | 0.093 |
| Persistencia 0/1 | 0.172 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
