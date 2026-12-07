# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 14:08 (hora de Ciudad de México).

## Último pronóstico: 07/12 14:08 a 15:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 8-13 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 0 / 10 | 0.98 | 0.01 | 0-5 |
| 260 Av. Juárez-Balderas | 0 / 19 | 0.94 | 0.01 | 1-12 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.80 | 16-22 |
| 555 Ribera de San Cosme - Insurg | 1 / 32 | 0.76 | 0.00 | 1-12 |
| 026 Reforma - Versalles | 9 / 12 | 0.00 | 0.65 | 6-12 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.61 | 0.00 | 0-8 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.58 | 0.01 | 1-8 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (13/13) a 041 (0/30)
2. Llevar **12 bicis** de 114 (21/22) a 263 (0/28)
3. Llevar **6 bicis** de 119 (19/25) a 048 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1472 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.094 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
