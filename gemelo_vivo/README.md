# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 07:14 (hora de Ciudad de México).

## Último pronóstico: 08/12 07:13 a 08:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 1.00 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.96 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 6 / 15 | 0.00 | 0.56 | 8-15 |
| 010 Reforma - Ramírez | 6 / 25 | 0.47 | 0.00 | 0-9 |
| 114 Lucerna-Abraham González | 3 / 18 | 0.45 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 1 / 14 | 0.42 | 0.01 | 1-9 |
| 008 Reforma - General Prim | 2 / 13 | 0.41 | 0.00 | 0-5 |
| 116 Londres-Roma | 3 / 22 | 0.29 | 0.00 | 1-9 |
| 260 Av. Juárez-Balderas | 13 / 20 | 0.24 | 0.00 | 0-10 |
| 259 Tómas Alva Edison-Ponciano A | 22 / 26 | 0.00 | 0.23 | 16-24 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 259 (22/26) a 041 (0/30)
2. Llevar **12 bicis** de 450 (28/30) a 086 (2/16)
3. Llevar **6 bicis** de 118 (6/15) a 010 (6/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1515 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.215 | 0.093 |
| Persistencia | 0.216 | 0.079 |
| Persistencia 0/1 | 0.216 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
