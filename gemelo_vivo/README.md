# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 15:03 (hora de Ciudad de México).

## Último pronóstico: 15/12 15:03 a 16:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.0 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 259 Tómas Alva Edison-Ponciano A | 0 / 25 | 1.00 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 12 | 0.99 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 0 / 32 | 0.99 | 0.00 | 0-8 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 23 | 0.98 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.97 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 17 | 0.96 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.94 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 3 / 32 | 0.90 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (20/21) a 026 (0/12)
2. Llevar **17 bicis** de 098 (26/28) a 010 (1/23)
3. Llevar **14 bicis** de 117 (21/28) a 270 (3/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2035 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
