# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 15:53 (hora de Ciudad de México).

## Último pronóstico: 19/12 15:53 a 16:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.99 | 18-21 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.97 | 8-15 |
| 107-108 Tolsa-Balderas | 0 / 57 | 0.97 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 28 / 29 | 0.00 | 0.93 | 25-29 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.80 | 23-27 |
| 048 Independencia - Azueta | 10 / 11 | 0.02 | 0.76 | 4-11 |
| 041 Reforma - Av. de la Repúblic | 3 / 29 | 0.65 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 26 / 28 | 0.00 | 0.65 | 22-28 |
| 008 Reforma - General Prim | 1 / 17 | 0.63 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 16 / 18 | 0.00 | 0.56 | 12-18 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 119 (28/29) a 107-108 (0/57)
2. Llevar **13 bicis** de 114 (21/21) a 041 (3/29)
3. Llevar **6 bicis** de 113 (15/15) a 008 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2325 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
