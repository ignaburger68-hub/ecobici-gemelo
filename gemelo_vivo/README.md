# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 11:14 (hora de Ciudad de México).

## Último pronóstico: 04/12 11:14 a 12:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 1.00 | 8-11 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.98 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.97 | 9-12 |
| 116 Londres-Roma | 17 / 18 | 0.00 | 0.96 | 15-18 |
| 031 Hamburgo - Insurgentes | 31 / 32 | 0.00 | 0.94 | 29-32 |
| 117 Londres-Nápoles | 24 / 26 | 0.00 | 0.91 | 22-26 |
| 115 Roma-Dinamarca | 23 / 24 | 0.00 | 0.83 | 19-24 |
| 255 José Rosas Moreno-Guillermo  | 1 / 31 | 0.79 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 14 / 17 | 0.00 | 0.60 | 12-17 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.46 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 031 (31/32) a 255 (1/31)
2. Llevar **13 bicis** de 116 (17/18) a 263 (0/26)
3. Llevar **15 bicis** de 117 (24/26) a 041 (2/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1244 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.221 | 0.092 |
| Persistencia | 0.223 | 0.076 |
| Persistencia 0/1 | 0.223 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
