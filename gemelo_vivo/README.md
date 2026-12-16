# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 11:14 (hora de Ciudad de México).

## Último pronóstico: 16/12 11:14 a 12:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 114 Lucerna-Abraham González | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.98 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.98 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 28 / 30 | 0.00 | 0.90 | 27-30 |
| 113 General Prim-Versalles | 9 / 10 | 0.00 | 0.86 | 6-10 |
| 555 Ribera de San Cosme - Insurg | 32 / 33 | 0.00 | 0.68 | 25-33 |
| 112 Av. Morelos-Abraham González | 1 / 19 | 0.61 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 15 | 0.51 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.49 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 117 (28/30) a 041 (0/27)
2. Llevar **8 bicis** de 114 (20/20) a 086 (0/13)
3. Llevar **10 bicis** de 098 (31/31) a 010 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2090 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.198 | 0.093 |
| Persistencia 0/1 | 0.198 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
