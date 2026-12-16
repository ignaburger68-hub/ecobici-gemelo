# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 08:51 (hora de Ciudad de México).

## Último pronóstico: 16/12 08:51 a 09:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 0 / 34 | 1.00 | 0.00 | 1-8 |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 1.00 | 8-11 |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 1.00 | 0.01 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 15 | 1.00 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 1.00 | 0.00 | 0-3 |
| 107-108 Tolsa-Balderas | 4 / 57 | 0.99 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.99 | 0.01 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 27 | 0.99 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.98 | 0.00 | 0-2 |
| 029 Reforma - Bucareli | 0 / 32 | 0.98 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (11/11) a 107-108 (4/57)
2. Llevar **14 bicis** de 117 (17/31) a 555 (0/34)
3. Llevar **13 bicis** de 115 (19/25) a 086 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2080 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.198 | 0.093 |
| Persistencia 0/1 | 0.198 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
