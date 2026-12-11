# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 13:04 (hora de Ciudad de México).

## Último pronóstico: 11/12 13:04 a 14:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 11-15 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.98 | 8-12 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.97 | 12-19 |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.96 | 13-19 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.79 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.79 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.78 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 18 / 20 | 0.00 | 0.62 | 14-20 |
| 029 Reforma - Bucareli | 2 / 31 | 0.58 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 3 / 8 | 0.54 | 0.10 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (15/15) a 041 (3/30)
2. Llevar **10 bicis** de 116 (19/19) a 020 (1/19)
3. Llevar **6 bicis** de 118 (19/19) a 086 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1754 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.205 | 0.096 |
| Persistencia | 0.203 | 0.088 |
| Persistencia 0/1 | 0.203 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
