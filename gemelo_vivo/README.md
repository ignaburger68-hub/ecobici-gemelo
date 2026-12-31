# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 14:11 (hora de Ciudad de México).

## Último pronóstico: 31/12 14:11 a 15:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.98 | 0.01 | 0-6 |
| 010 Reforma - Ramírez | 1 / 25 | 0.93 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 33 / 35 | 0.00 | 0.93 | 32-35 |
| 115 Roma-Dinamarca | 1 / 22 | 0.92 | 0.00 | 0-5 |
| 116 Londres-Roma | 1 / 22 | 0.84 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 2 / 13 | 0.79 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 10 | 0.75 | 0.03 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.72 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.71 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 3 / 22 | 0.51 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 031 (33/35) a 010 (1/25)
2. Llevar **12 bicis** de 098 (21/30) a 115 (1/22)
3. Llevar **9 bicis** de 031 (33/35) a 116 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3171 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
