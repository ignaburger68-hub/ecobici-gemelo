# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 10:56 (hora de Ciudad de México).

## Último pronóstico: 11/12 10:56 a 11:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 22 / 22 | 0.00 | 1.00 | 14-22 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 13-19 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.95 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 8 | 0.90 | 0.01 | 0-4 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.86 | 11-15 |
| 086 Sullivan-Insurgentes | 1 / 12 | 0.85 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.74 | 16-22 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.58 | 0.00 | 1-8 |
| 026 Reforma - Versalles | 10 / 12 | 0.03 | 0.44 | 4-12 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 116 (22/22) a 041 (0/31)
2. Llevar **12 bicis** de 118 (19/19) a 003 (0/29)
3. Llevar **7 bicis** de 113 (14/15) a 086 (1/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1745 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.206 | 0.096 |
| Persistencia | 0.204 | 0.087 |
| Persistencia 0/1 | 0.204 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
