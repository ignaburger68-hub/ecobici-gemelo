# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 16:00 (hora de Ciudad de México).

## Último pronóstico: 15/12 15:59 a 16:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 23 | 0.99 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 0 / 13 | 0.98 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.98 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.92 | 0.00 | 1-10 |
| 107-108 Tolsa-Balderas | 1 / 57 | 0.85 | 0.00 | 0-7 |
| 003 Reforma - Insurgentes | 1 / 31 | 0.82 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.80 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.00 | 0.77 | 7-14 |
| 029 Reforma - Bucareli | 2 / 32 | 0.75 | 0.00 | 0-7 |
| 116 Londres-Roma | 20 / 21 | 0.00 | 0.74 | 13-21 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 116 (20/21) a 010 (0/23)
2. Llevar **9 bicis** de 119 (23/26) a 026 (0/13)
3. Llevar **7 bicis** de 012 (13/14) a 107-108 (1/57)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2039 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.048 |
| Sin resincronizar | 0.200 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
