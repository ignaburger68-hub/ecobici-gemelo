# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 19:40 (hora de Ciudad de México).

## Último pronóstico: 09/12 19:40 a 20:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 30 / 35 | 0.00 | 0.92 | 31-35 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.85 | 7-11 |
| 029 Reforma - Bucareli | 33 / 35 | 0.00 | 0.72 | 27-35 |
| 003 Reforma - Insurgentes | 3 / 31 | 0.64 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 14 / 17 | 0.00 | 0.64 | 11-17 |
| 118 Liverpool-Dinamarca | 3 / 19 | 0.42 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 4 / 30 | 0.34 | 0.00 | 1-10 |
| 008 Reforma - General Prim | 4 / 17 | 0.28 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 3 / 14 | 0.27 | 0.01 | 1-9 |
| 020 Reforma- Río Támesis | 5 / 23 | 0.24 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (30/35) a 003 (3/31)
2. Llevar **13 bicis** de 029 (33/35) a 117 (4/30)
3. Llevar **6 bicis** de 048 (10/11) a 118 (3/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1639 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.082 |
| Persistencia 0/1 | 0.212 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
