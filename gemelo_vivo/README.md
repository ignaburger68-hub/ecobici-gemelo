# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 10:16 (hora de Ciudad de México).

## Último pronóstico: 03/12 10:16 a 11:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.5 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 1.00 | 15-17 |
| 117 Londres-Nápoles | 27 / 27 | 0.00 | 1.00 | 24-27 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 8-12 |
| 116 Londres-Roma | 18 / 18 | 0.00 | 0.99 | 15-18 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.98 | 15-18 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.96 | 0.19 | 0-4 |
| 008 Reforma - General Prim | 14 / 14 | 0.00 | 0.96 | 10-14 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.94 | 10-14 |
| 031 Hamburgo - Insurgentes | 27 / 28 | 0.00 | 0.93 | 24-28 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (27/27) a 041 (0/30)
2. Llevar **11 bicis** de 118 (17/17) a 260 (1/17)
3. Llevar **10 bicis** de 031 (27/28) a 086 (2/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1168 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.107 | 0.040 |
| Sin resincronizar | 0.232 | 0.087 |
| Persistencia | 0.236 | 0.068 |
| Persistencia 0/1 | 0.236 | 0.068 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
