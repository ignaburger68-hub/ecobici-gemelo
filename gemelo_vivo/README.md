# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 20:47 (hora de Ciudad de México).

## Último pronóstico: 04/12 20:47 a 21:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.5 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 13 | 1.00 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 24 | 0.98 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 0 / 9 | 0.97 | 0.01 | 0-4 |
| 115 Roma-Dinamarca | 1 / 27 | 0.93 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 1 / 26 | 0.91 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 25 | 0.82 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 17 | 0.70 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 16 / 17 | 0.00 | 0.62 | 12-17 |
| 086 Sullivan-Insurgentes | 5 / 16 | 0.61 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 098 (26/30) a 010 (1/24)
2. Llevar **11 bicis** de 114 (16/17) a 115 (1/27)
3. Llevar **10 bicis** de 450 (22/29) a 026 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1284 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.219 | 0.096 |
| Persistencia | 0.221 | 0.080 |
| Persistencia 0/1 | 0.221 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
