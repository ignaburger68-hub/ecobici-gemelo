# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 14:04 (hora de Ciudad de México).

## Último pronóstico: 03/12 14:04 a 15:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 12 / 12 | 0.00 | 0.99 | 7-12 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.99 | 8-13 |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 0.97 | 21-27 |
| 555 Ribera de San Cosme - Insurg | 0 / 30 | 0.95 | 0.00 | 1-12 |
| 107-108 Tolsa-Balderas | 8 / 8 | 0.24 | 0.95 | 2-8 |
| 117 Londres-Nápoles | 25 / 26 | 0.00 | 0.90 | 20-26 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.90 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.85 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 11 / 12 | 0.00 | 0.84 | 6-12 |
| 119 Turín-Abraham González | 18 / 21 | 0.00 | 0.76 | 15-21 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 119 (18/21) a 256 (1/20)
2. Llevar **8 bicis** de 012 (13/13) a 555 (0/30)
3. Llevar **15 bicis** de 117 (25/26) a 041 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1184 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.040 |
| Sin resincronizar | 0.229 | 0.088 |
| Persistencia | 0.233 | 0.070 |
| Persistencia 0/1 | 0.233 | 0.070 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
