# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 18:02 (hora de Ciudad de México).

## Último pronóstico: 25/12 18:02 a 19:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.0 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.98 | 0.00 | 1-9 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.92 | 28-31 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.83 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 2 / 29 | 0.71 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 9 | 0.61 | 0.03 | 0-6 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.51 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 4 / 14 | 0.32 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 4 / 17 | 0.24 | 0.00 | 0-6 |
| 107-108 Tolsa-Balderas | 4 / 54 | 0.20 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 270 (30/31) a 041 (0/30)
2. Llevar **7 bicis** de 555 (15/34) a 026 (0/14)
3. Llevar **8 bicis** de 450 (14/29) a 114 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2760 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.172 | 0.092 |
| Persistencia 0/1 | 0.172 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
