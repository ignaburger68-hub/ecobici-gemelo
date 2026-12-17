# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 17:29 (hora de Ciudad de México).

## Último pronóstico: 17/12 17:29 a 18:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.77** y las **devoluciones por 0.82** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 1.00 | 26-32 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 1.00 | 11-16 |
| 026 Reforma - Versalles | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 27 | 0.98 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.96 | 8-18 |
| 020 Reforma- Río Támesis | 2 / 17 | 0.83 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 4 / 25 | 0.70 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 10 / 11 | 0.23 | 0.68 | 0-9 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.46 | 0.00 | 1-11 |
| 048 Independencia - Azueta | 4 / 8 | 0.19 | 0.46 | 1-8 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 029 (32/32) a 010 (0/27)
2. Llevar **12 bicis** de 086 (16/16) a 026 (0/15)
3. Llevar **13 bicis** de 555 (21/31) a 115 (4/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2188 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.196 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
