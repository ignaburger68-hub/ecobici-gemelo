# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 21:03 (hora de Ciudad de México).

## Último pronóstico: 08/12 21:03 a 22:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 12 | 0.99 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.98 | 17-20 |
| 008 Reforma - General Prim | 0 / 14 | 0.98 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 0.98 | 26-31 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.97 | 29-34 |
| 259 Tómas Alva Edison-Ponciano A | 22 / 23 | 0.00 | 0.83 | 21-23 |
| 115 Roma-Dinamarca | 1 / 21 | 0.81 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 18 / 21 | 0.00 | 0.79 | 17-21 |
| 270 De la República-Ponciano Arr | 27 / 28 | 0.00 | 0.78 | 21-28 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 555 (31/31) a 026 (0/12)
2. Llevar **12 bicis** de 260 (20/20) a 115 (1/21)
3. Llevar **15 bicis** de 029 (34/34) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1573 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.096 |
| Persistencia | 0.212 | 0.083 |
| Persistencia 0/1 | 0.212 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
