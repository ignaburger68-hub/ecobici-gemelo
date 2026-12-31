# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 12:03 (hora de Ciudad de México).

## Último pronóstico: 31/12 12:03 a 13:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.94 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.92 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 1 / 13 | 0.83 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.74 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 3 / 23 | 0.74 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 4 / 26 | 0.63 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 3 / 26 | 0.38 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.36 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 7 / 33 | 0.34 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 031 (32/35) a 041 (1/27)
2. Llevar **11 bicis** de 107-108 (29/55) a 086 (1/17)
3. Llevar **7 bicis** de 003 (21/29) a 048 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3162 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
