# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 19:57 (hora de Ciudad de México).

## Último pronóstico: 11/12 19:57 a 20:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.98 | 25-30 |
| 026 Reforma - Versalles | 0 / 13 | 0.98 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.97 | 27-34 |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 0.97 | 5-9 |
| 263 Sadi Carnot - Gómez Farias | 28 / 29 | 0.00 | 0.92 | 27-29 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.75 | 23-27 |
| 107-108 Tolsa-Balderas | 56 / 58 | 0.00 | 0.75 | 52-58 |
| 020 Reforma- Río Támesis | 2 / 23 | 0.73 | 0.00 | 0-6 |
| 116 Londres-Roma | 18 / 20 | 0.00 | 0.72 | 14-20 |
| 113 General Prim-Versalles | 2 / 11 | 0.69 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 270 (30/30) a 026 (0/13)
2. Llevar **13 bicis** de 029 (34/34) a 020 (2/23)
3. Llevar **6 bicis** de 263 (28/29) a 113 (2/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1783 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
