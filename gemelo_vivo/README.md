# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 14:43 (hora de Ciudad de México).

## Último pronóstico: 11/12 14:43 a 15:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 23 | 0.99 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 14 | 0.01 | 0.98 | 6-14 |
| 048 Independencia - Azueta | 1 / 9 | 0.91 | 0.03 | 0-6 |
| 086 Sullivan-Insurgentes | 9 / 13 | 0.00 | 0.77 | 8-13 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.68 | 0.00 | 1-11 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.66 | 10-19 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.63 | 0.00 | 0-7 |
| 116 Londres-Roma | 17 / 21 | 0.00 | 0.57 | 14-21 |
| 115 Roma-Dinamarca | 23 / 25 | 0.00 | 0.44 | 13-23 |
| 085 Rosas Moreno - Sullivan | 4 / 15 | 0.39 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 086 (9/13) a 020 (0/23)
2. Llevar **6 bicis** de 113 (14/14) a 048 (1/9)
3. Llevar **7 bicis** de 116 (17/21) a 012 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1761 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
