# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 14:37 (hora de Ciudad de México).

## Último pronóstico: 08/12 14:37 a 15:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.3 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 12 / 12 | 0.01 | 0.99 | 5-11 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-4 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.97 | 15-20 |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 0.97 | 13-20 |
| 119 Turín-Abraham González | 21 / 23 | 0.00 | 0.85 | 17-23 |
| 026 Reforma - Versalles | 11 / 12 | 0.01 | 0.85 | 6-12 |
| 113 General Prim-Versalles | 10 / 11 | 0.01 | 0.84 | 5-11 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.77 | 14-20 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.72 | 16-23 |
| 118 Liverpool-Dinamarca | 15 / 16 | 0.00 | 0.71 | 8-16 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (20/20) a 263 (0/29)
2. Llevar **13 bicis** de 119 (21/23) a 107-108 (1/57)
3. Llevar **10 bicis** de 260 (18/20) a 041 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1546 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.213 | 0.080 |
| Persistencia 0/1 | 0.213 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
