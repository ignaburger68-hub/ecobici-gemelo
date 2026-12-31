# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 12:45 (hora de Ciudad de México).

## Último pronóstico: 31/12 12:45 a 13:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 10 | 0.84 | 0.01 | 0-5 |
| 115 Roma-Dinamarca | 2 / 23 | 0.78 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.75 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 2 / 15 | 0.71 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 1 / 13 | 0.69 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.66 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 4 / 13 | 0.26 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 107-108 (25/53) a 116 (0/22)
2. Llevar **13 bicis** de 003 (21/29) a 041 (0/27)
3. Llevar **10 bicis** de 255 (21/34) a 010 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3165 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
