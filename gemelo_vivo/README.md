# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 22:02 (hora de Ciudad de México).

## Último pronóstico: 18/12 22:02 a 23:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 0.99 | 24-27 |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.98 | 5-10 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.97 | 26-31 |
| 026 Reforma - Versalles | 1 / 11 | 0.92 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 28 / 30 | 0.00 | 0.69 | 25-30 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.69 | 15-20 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.67 | 11-15 |
| 119 Turín-Abraham González | 26 / 27 | 0.00 | 0.52 | 21-27 |
| 113 General Prim-Versalles | 2 / 11 | 0.48 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 098 (27/27) a 026 (1/11)
2. Llevar **16 bicis** de 041 (28/30) a 115 (0/22)
3. Llevar **10 bicis** de 029 (31/31) a 010 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2279 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
