# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 10:59 (hora de Ciudad de México).

## Último pronóstico: 03/12 10:58 a 11:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 18 / 18 | 0.00 | 1.00 | 16-18 |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.99 | 15-18 |
| 114 Lucerna-Abraham González | 19 / 19 | 0.00 | 0.99 | 16-19 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 8-12 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 107-108 Tolsa-Balderas | 3 / 3 | 0.46 | 0.99 | 1-3 |
| 008 Reforma - General Prim | 14 / 14 | 0.00 | 0.98 | 11-14 |
| 010 Reforma - Ramírez | 20 / 20 | 0.00 | 0.98 | 15-20 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.97 | 0.15 | 0-4 |
| 031 Hamburgo - Insurgentes | 27 / 28 | 0.00 | 0.95 | 25-28 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (18/18) a 260 (1/17)
2. Llevar **9 bicis** de 031 (27/28) a 085 (1/14)
3. Llevar **15 bicis** de 117 (23/25) a 255 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1171 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.107 | 0.040 |
| Sin resincronizar | 0.231 | 0.087 |
| Persistencia | 0.235 | 0.069 |
| Persistencia 0/1 | 0.235 | 0.069 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
