# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 22:14 (hora de Ciudad de México).

## Último pronóstico: 04/12 22:13 a 23:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 19 | 1.00 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 2 / 28 | 0.88 | 0.00 | 0-2 |
| 029 Reforma - Bucareli | 2 / 33 | 0.78 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 19 / 20 | 0.00 | 0.74 | 16-20 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.67 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.65 | 26-30 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.64 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 16 | 0.63 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 21 | 0.57 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 098 (28/30) a 010 (0/26)
2. Llevar **12 bicis** de 112 (19/20) a 117 (2/28)
3. Llevar **13 bicis** de 119 (21/24) a 029 (2/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1290 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.219 | 0.096 |
| Persistencia | 0.220 | 0.079 |
| Persistencia 0/1 | 0.220 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
