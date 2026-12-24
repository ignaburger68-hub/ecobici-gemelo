# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 16:21 (hora de Ciudad de México).

## Último pronóstico: 24/12 16:21 a 17:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 031 Hamburgo - Insurgentes | 0 / 35 | 0.99 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 0 / 28 | 0.98 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 0 / 14 | 0.98 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 0 / 9 | 0.98 | 0.02 | 0-5 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.91 | 11-15 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.91 | 23-26 |
| 115 Roma-Dinamarca | 1 / 24 | 0.89 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.81 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 28 / 30 | 0.00 | 0.80 | 26-30 |
| 008 Reforma - General Prim | 1 / 17 | 0.74 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (14/15) a 031 (0/35)
2. Llevar **14 bicis** de 259 (25/26) a 115 (1/24)
3. Llevar **16 bicis** de 450 (28/30) a 098 (0/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2682 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
