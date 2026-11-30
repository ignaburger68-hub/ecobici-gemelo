# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 10:15 (hora de Ciudad de México).

## Último pronóstico: 30/11 10:15 a 11:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 1.00 | 14-17 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 098 Emilio Dondé-Av. Balderas | 0 / 27 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 28 / 28 | 0.00 | 0.98 | 24-28 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.97 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.97 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 0 / 18 | 0.94 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 0.92 | 0.00 | 2-10 |
| 115 Roma-Dinamarca | 19 / 20 | 0.00 | 0.85 | 15-20 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 118 (17/17) a 098 (0/27)
2. Llevar **13 bicis** de 117 (28/28) a 020 (0/20)
3. Llevar **8 bicis** de 113 (15/15) a 086 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

955 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.234 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
