# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 13:09 (hora de Ciudad de México).

## Último pronóstico: 15/12 13:09 a 14:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.3 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 23 | 0.99 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 0 / 32 | 0.98 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 9 | 0.07 | 0.98 | 2-9 |
| 026 Reforma - Versalles | 0 / 13 | 0.97 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.97 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.96 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 11 / 12 | 0.00 | 0.96 | 8-12 |
| 029 Reforma - Bucareli | 1 / 31 | 0.91 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 1 / 20 | 0.86 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (11/12) a 041 (1/27)
2. Llevar **15 bicis** de 098 (27/29) a 010 (0/23)
3. Llevar **11 bicis** de 116 (20/22) a 270 (0/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2027 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.198 | 0.091 |
| Persistencia 0/1 | 0.198 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
