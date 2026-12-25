# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 16:49 (hora de Ciudad de México).

## Último pronóstico: 25/12 16:49 a 17:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.98 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 1 / 29 | 0.86 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 14 | 0.81 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 1 / 9 | 0.75 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 3 / 25 | 0.52 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.49 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 2 / 55 | 0.46 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 3 / 14 | 0.32 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 27 / 31 | 0.00 | 0.29 | 24-31 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 270 (27/31) a 041 (0/30)
2. Llevar **14 bicis** de 263 (20/27) a 117 (1/29)
3. Llevar **7 bicis** de 260 (12/20) a 026 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2755 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
