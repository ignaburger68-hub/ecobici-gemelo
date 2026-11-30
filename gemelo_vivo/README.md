# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 14:31 (hora de Ciudad de México).

## Último pronóstico: 30/11 14:31 a 15:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.02 | 0.99 | 6-14 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 0.98 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.96 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 1 / 10 | 0.87 | 0.02 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 1 / 35 | 0.87 | 0.00 | 0-10 |
| 012 Río Lerma - Villalongín | 3 / 15 | 0.68 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 2 / 31 | 0.60 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 4 / 19 | 0.60 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 3 / 30 | 0.57 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (15/15) a 256 (1/22)
2. Llevar **11 bicis** de 114 (20/23) a 041 (0/32)
3. Llevar **16 bicis** de 107-108 (40/58) a 555 (1/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

973 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
