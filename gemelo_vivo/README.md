# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 14:01 (hora de Ciudad de México).

## Último pronóstico: 11/12 14:01 a 15:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.5 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.97 | 0.00 | 1-8 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.94 | 0.08 | 1-11 |
| 116 Londres-Roma | 16 / 18 | 0.00 | 0.84 | 13-18 |
| 029 Reforma - Bucareli | 1 / 32 | 0.72 | 0.00 | 1-12 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.69 | 12-19 |
| 115 Roma-Dinamarca | 24 / 25 | 0.00 | 0.63 | 16-25 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.62 | 8-15 |
| 008 Reforma - General Prim | 14 / 16 | 0.00 | 0.52 | 10-16 |
| 048 Independencia - Azueta | 4 / 8 | 0.47 | 0.23 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 116 (16/18) a 041 (0/29)
2. Llevar **10 bicis** de 118 (17/19) a 270 (0/31)
3. Llevar **6 bicis** de 113 (13/15) a 029 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1758 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.204 | 0.096 |
| Persistencia | 0.203 | 0.088 |
| Persistencia 0/1 | 0.203 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
