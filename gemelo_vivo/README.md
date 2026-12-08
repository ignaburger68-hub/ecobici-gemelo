# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 08:25 (hora de Ciudad de México).

## Último pronóstico: 08/12 08:25 a 09:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 1.00 | 11-15 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 1.00 | 17-19 |
| 117 Londres-Nápoles | 20 / 31 | 0.00 | 0.96 | 30-31 |
| 113 General Prim-Versalles | 7 / 15 | 0.00 | 0.94 | 14-15 |
| 115 Roma-Dinamarca | 19 / 27 | 0.00 | 0.84 | 24-27 |
| 020 Reforma- Río Támesis | 18 / 22 | 0.00 | 0.81 | 15-22 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.03 | 0.69 | 4-14 |
| 256 Gómez Farías-Sadi Carnot | 6 / 21 | 0.66 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 18 / 27 | 0.00 | 0.60 | 21-27 |
| 114 Lucerna-Abraham González | 10 / 23 | 0.00 | 0.55 | 15-23 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 117 (20/31) a 256 (6/21)
2. Llevar **16 bicis** de 118 (19/19) a 555 (5/30)
3. Llevar **13 bicis** de 026 (15/15) a 003 (6/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1520 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.044 |
| Sin resincronizar | 0.214 | 0.093 |
| Persistencia | 0.215 | 0.079 |
| Persistencia 0/1 | 0.215 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
