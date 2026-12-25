# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 15:37 (hora de Ciudad de México).

## Último pronóstico: 25/12 15:37 a 16:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · lluvia 0.1 mm/h · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.78** y las **devoluciones por 0.83** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.945 | 0.967 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.80 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 1 / 9 | 0.79 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.72 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 2 / 25 | 0.63 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 33 / 34 | 0.00 | 0.62 | 24-33 |
| 117 Londres-Nápoles | 2 / 29 | 0.55 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 22 / 24 | 0.00 | 0.52 | 19-24 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 555 (33/34) a 041 (0/30)
2. Llevar **9 bicis** de 003 (22/24) a 026 (0/14)
3. Llevar **9 bicis** de 270 (27/31) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2750 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
