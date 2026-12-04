# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 18:35 (hora de Ciudad de México).

## Último pronóstico: 03/12 18:35 a 19:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 16-19 |
| 107-108 Tolsa-Balderas | 2 / 2 | 0.96 | 1.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 28 / 29 | 0.00 | 1.00 | 27-29 |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 1.00 | 27-30 |
| 048 Independencia - Azueta | 6 / 9 | 0.03 | 0.84 | 4-9 |
| 041 Reforma - Av. de la Repúblic | 23 / 28 | 0.00 | 0.83 | 23-28 |
| 259 Tómas Alva Edison-Ponciano A | 20 / 24 | 0.00 | 0.83 | 21-24 |
| 450 Ramos Arizpe- Av México Teno | 18 / 27 | 0.00 | 0.81 | 24-27 |
| 116 Londres-Roma | 14 / 16 | 0.02 | 0.80 | 5-15 |
| 112 Av. Morelos-Abraham González | 15 / 17 | 0.00 | 0.79 | 11-17 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 260 (19/19) a 115 (5/23)
2. Llevar **18 bicis** de 555 (28/29) a 031 (6/26)
3. Llevar **15 bicis** de 029 (30/30) a 263 (10/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1203 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.105 | 0.042 |
| Sin resincronizar | 0.225 | 0.090 |
| Persistencia | 0.229 | 0.074 |
| Persistencia 0/1 | 0.229 | 0.074 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
