# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 18:50 (hora de Ciudad de México).

## Último pronóstico: 03/12 18:49 a 19:49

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
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 17-19 |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 1.00 | 27-30 |
| 555 Ribera de San Cosme - Insurg | 28 / 29 | 0.00 | 1.00 | 24-29 |
| 107-108 Tolsa-Balderas | 3 / 3 | 0.76 | 1.00 | 1-3 |
| 041 Reforma - Av. de la Repúblic | 28 / 28 | 0.00 | 1.00 | 23-28 |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 1.00 | 5-9 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.01 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 23 / 27 | 0.00 | 0.97 | 24-27 |
| 259 Tómas Alva Edison-Ponciano A | 21 / 24 | 0.00 | 0.90 | 21-24 |
| 112 Av. Morelos-Abraham González | 16 / 17 | 0.00 | 0.90 | 12-17 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 555 (28/29) a 085 (0/14)
2. Llevar **16 bicis** de 260 (19/19) a 263 (9/27)
3. Llevar **13 bicis** de 029 (30/30) a 031 (7/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1204 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
