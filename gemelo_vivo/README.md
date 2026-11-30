# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 14:17 (hora de Ciudad de México).

## Último pronóstico: 30/11 14:17 a 15:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.99 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 0 / 32 | 0.98 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.98 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.97 | 15-23 |
| 555 Ribera de San Cosme - Insurg | 0 / 34 | 0.96 | 0.00 | 0-8 |
| 029 Reforma - Bucareli | 0 / 33 | 0.96 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 14 / 15 | 0.01 | 0.87 | 6-14 |
| 117 Londres-Nápoles | 2 / 28 | 0.71 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 4 / 22 | 0.69 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 114 (23/23) a 041 (0/31)
2. Llevar **8 bicis** de 113 (14/15) a 555 (0/34)
3. Llevar **9 bicis** de 107-108 (46/59) a 012 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

972 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
