# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 13:38 (hora de Ciudad de México).

## Último pronóstico: 04/12 13:38 a 14:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 116 Londres-Roma | 16 / 17 | 0.00 | 0.88 | 12-17 |
| 119 Turín-Abraham González | 19 / 22 | 0.00 | 0.86 | 19-22 |
| 026 Reforma - Versalles | 11 / 12 | 0.00 | 0.85 | 8-12 |
| 555 Ribera de San Cosme - Insurg | 1 / 29 | 0.79 | 0.00 | 1-10 |
| 048 Independencia - Azueta | 7 / 8 | 0.10 | 0.78 | 1-8 |
| 114 Lucerna-Abraham González | 16 / 17 | 0.00 | 0.77 | 12-17 |
| 098 Emilio Dondé-Av. Balderas | 27 / 30 | 0.00 | 0.73 | 24-30 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.72 | 11-15 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.71 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 119 (19/22) a 041 (0/29)
2. Llevar **10 bicis** de 116 (16/17) a 555 (1/29)
3. Llevar **13 bicis** de 098 (27/30) a 255 (2/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1254 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.044 |
| Sin resincronizar | 0.220 | 0.093 |
| Persistencia | 0.222 | 0.077 |
| Persistencia 0/1 | 0.222 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
