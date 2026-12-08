# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 12:14 (hora de Ciudad de México).

## Último pronóstico: 08/12 12:14 a 13:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 1.00 | 16-21 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 1.00 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 0.99 | 15-20 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.99 | 18-22 |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 0.99 | 23-30 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.98 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 23 | 0.98 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 16 / 16 | 0.00 | 0.97 | 10-16 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 116 (21/21) a 270 (0/31)
2. Llevar **13 bicis** de 114 (22/22) a 256 (0/20)
3. Llevar **8 bicis** de 113 (13/13) a 041 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1536 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.214 | 0.080 |
| Persistencia 0/1 | 0.214 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
