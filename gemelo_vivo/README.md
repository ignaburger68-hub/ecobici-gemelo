# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 13:56 (hora de Ciudad de México).

## Último pronóstico: 12/12 13:55 a 14:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.7 °C** · lluvia 0.1 mm/h · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.901 | 0.896 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 048 Independencia - Azueta | 7 / 8 | 0.08 | 0.72 | 2-8 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.71 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.65 | 8-14 |
| 115 Roma-Dinamarca | 2 / 25 | 0.63 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 3 / 31 | 0.29 | 0.00 | 0-8 |
| 086 Sullivan-Insurgentes | 5 / 15 | 0.24 | 0.01 | 0-9 |
| 020 Reforma- Río Támesis | 5 / 23 | 0.23 | 0.00 | 0-8 |
| 118 Liverpool-Dinamarca | 5 / 18 | 0.20 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (15/15) a 041 (2/31)
2. Llevar **6 bicis** de 026 (13/14) a 114 (0/22)
3. Llevar **3 bicis** de 048 (7/8) a 115 (2/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1818 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
