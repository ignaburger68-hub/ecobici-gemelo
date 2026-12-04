# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 12:41 (hora de Ciudad de México).

## Último pronóstico: 04/12 12:41 a 13:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 16 / 16 | 0.00 | 0.99 | 12-16 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.98 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.98 | 8-12 |
| 115 Roma-Dinamarca | 23 / 23 | 0.00 | 0.95 | 16-23 |
| 119 Turín-Abraham González | 22 / 23 | 0.00 | 0.87 | 19-23 |
| 555 Ribera de San Cosme - Insurg | 2 / 30 | 0.84 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 2 / 20 | 0.80 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.78 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 25 / 26 | 0.00 | 0.72 | 18-26 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 114 (16/16) a 003 (0/29)
2. Llevar **13 bicis** de 119 (22/23) a 555 (2/30)
3. Llevar **11 bicis** de 115 (23/23) a 256 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1250 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.220 | 0.093 |
| Persistencia | 0.223 | 0.077 |
| Persistencia 0/1 | 0.223 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
