# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 08:02 (hora de Ciudad de México).

## Último pronóstico: 11/12 08:02 a 09:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.3 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 11 / 12 | 0.00 | 0.97 | 9-12 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.87 | 0.01 | 2-15 |
| 116 Londres-Roma | 15 / 20 | 0.00 | 0.81 | 15-20 |
| 118 Liverpool-Dinamarca | 12 / 19 | 0.00 | 0.72 | 15-19 |
| 113 General Prim-Versalles | 6 / 14 | 0.00 | 0.70 | 10-14 |
| 086 Sullivan-Insurgentes | 2 / 11 | 0.68 | 0.09 | 0-7 |
| 270 De la República-Ponciano Arr | 27 / 28 | 0.00 | 0.60 | 16-27 |
| 048 Independencia - Azueta | 4 / 10 | 0.42 | 0.02 | 0-7 |
| 008 Reforma - General Prim | 7 / 13 | 0.00 | 0.39 | 7-13 |
| 041 Reforma - Av. de la Repúblic | 5 / 30 | 0.32 | 0.00 | 0-10 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 026 (11/12) a 041 (5/30)
2. Llevar **7 bicis** de 116 (15/20) a 256 (13/21)
3. Llevar **11 bicis** de 118 (12/19) a 107-108 (26/55)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1733 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.207 | 0.096 |
| Persistencia | 0.205 | 0.087 |
| Persistencia 0/1 | 0.205 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
