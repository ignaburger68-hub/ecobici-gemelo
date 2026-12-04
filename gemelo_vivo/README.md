# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 11:44 (hora de Ciudad de México).

## Último pronóstico: 04/12 11:44 a 12:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 18 / 18 | 0.00 | 0.99 | 15-18 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.99 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 0.99 | 7-11 |
| 114 Lucerna-Abraham González | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.99 | 23-28 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.97 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 7 | 0.76 | 0.02 | 0-4 |
| 115 Roma-Dinamarca | 22 / 23 | 0.00 | 0.68 | 16-23 |
| 255 José Rosas Moreno-Guillermo  | 2 / 31 | 0.67 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 19 / 23 | 0.00 | 0.58 | 16-23 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (18/18) a 263 (0/26)
2. Llevar **7 bicis** de 114 (17/17) a 012 (0/14)
3. Llevar **15 bicis** de 029 (28/28) a 255 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1246 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.220 | 0.092 |
| Persistencia | 0.223 | 0.077 |
| Persistencia 0/1 | 0.223 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
