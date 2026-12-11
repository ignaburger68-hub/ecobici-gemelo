# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 14:29 (hora de Ciudad de México).

## Último pronóstico: 11/12 14:29 a 15:29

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
| 116 Londres-Roma | 19 / 22 | 0.00 | 0.78 | 16-22 |
| 020 Reforma- Río Támesis | 1 / 23 | 0.75 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.73 | 0.00 | 0-8 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.69 | 10-18 |
| 048 Independencia - Azueta | 4 / 9 | 0.66 | 0.06 | 0-6 |
| 086 Sullivan-Insurgentes | 11 / 15 | 0.00 | 0.66 | 9-15 |
| 113 General Prim-Versalles | 13 / 15 | 0.01 | 0.65 | 6-14 |
| 115 Roma-Dinamarca | 24 / 25 | 0.00 | 0.64 | 14-24 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.64 | 0.00 | 1-10 |
| 260 Av. Juárez-Balderas | 16 / 21 | 0.00 | 0.56 | 12-21 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (19/22) a 270 (1/32)
2. Llevar **7 bicis** de 086 (11/15) a 020 (1/23)
3. Llevar **9 bicis** de 260 (16/21) a 041 (3/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1760 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.204 | 0.096 |
| Persistencia | 0.203 | 0.087 |
| Persistencia 0/1 | 0.203 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
