# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 11:27 (hora de Ciudad de México).

## Último pronóstico: 02/12 11:27 a 12:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 0 / 26 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 0 / 27 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.90 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 1 / 3 | 0.88 | 0.63 | 0-3 |
| 010 Reforma - Ramírez | 1 / 23 | 0.86 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 1 / 19 | 0.83 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 24 | 0.79 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 1 / 9 | 0.78 | 0.01 | 0-4 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 116 (18/21) a 555 (0/26)
2. Llevar **8 bicis** de 113 (13/14) a 270 (0/25)
3. Llevar **11 bicis** de 117 (27/29) a 041 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1102 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.240 | 0.060 |
| Persistencia 0/1 | 0.240 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
