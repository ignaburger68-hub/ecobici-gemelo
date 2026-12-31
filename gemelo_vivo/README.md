# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 13:00 (hora de Ciudad de México).

## Último pronóstico: 31/12 13:00 a 14:00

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
| 116 Londres-Roma | 1 / 22 | 0.93 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.92 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 22 | 0.89 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.81 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 2 / 13 | 0.43 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 5 / 25 | 0.41 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 5 / 31 | 0.40 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 3 / 14 | 0.39 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 3 / 10 | 0.38 | 0.04 | 0-7 |
| 086 Sullivan-Insurgentes | 5 / 17 | 0.34 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 031 (24/35) a 116 (1/22)
2. Llevar **13 bicis** de 107-108 (25/53) a 041 (1/27)
3. Llevar **10 bicis** de 003 (18/29) a 115 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3166 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.089 |
| Persistencia 0/1 | 0.162 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
