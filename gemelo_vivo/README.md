# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 22:42 (hora de Ciudad de México).

## Último pronóstico: 04/12 22:42 a 23:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 19 | 1.00 | 0.00 | 0-1 |
| 010 Reforma - Ramírez | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 0.95 | 4-9 |
| 029 Reforma - Bucareli | 1 / 34 | 0.90 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 1 / 28 | 0.90 | 0.00 | 0-1 |
| 115 Roma-Dinamarca | 1 / 27 | 0.85 | 0.00 | 0-2 |
| 119 Turín-Abraham González | 23 / 24 | 0.00 | 0.80 | 19-24 |
| 008 Reforma - General Prim | 1 / 16 | 0.74 | 0.00 | 0-2 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.69 | 26-30 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.66 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 119 (23/24) a 020 (0/19)
2. Llevar **19 bicis** de 098 (29/30) a 029 (1/34)
3. Llevar **9 bicis** de 260 (19/20) a 010 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1292 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.220 | 0.079 |
| Persistencia 0/1 | 0.220 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
