# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 21:57 (hora de Ciudad de México).

## Último pronóstico: 01/12 21:57 a 22:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 263 Sadi Carnot - Gómez Farias | 27 / 27 | 0.00 | 0.99 | 24-27 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.99 | 28-32 |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 0.99 | 29-32 |
| 270 De la República-Ponciano Arr | 27 / 27 | 0.00 | 0.98 | 24-27 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.91 | 24-26 |
| 260 Av. Juárez-Balderas | 15 / 17 | 0.00 | 0.83 | 12-17 |
| 119 Turín-Abraham González | 21 / 23 | 0.00 | 0.82 | 20-23 |
| 113 General Prim-Versalles | 1 / 14 | 0.70 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 1 / 16 | 0.69 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (32/32) a 003 (1/30)
2. Llevar **11 bicis** de 450 (29/29) a 118 (1/16)
3. Llevar **9 bicis** de 029 (32/32) a 113 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1075 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.236 | 0.081 |
| Persistencia | 0.240 | 0.060 |
| Persistencia 0/1 | 0.240 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
