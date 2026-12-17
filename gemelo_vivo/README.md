# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 15:47 (hora de Ciudad de México).

## Último pronóstico: 17/12 15:47 a 16:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.2 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 1.00 | 27-32 |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.99 | 18-21 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.97 | 0.02 | 1-8 |
| 012 Río Lerma - Villalongín | 0 / 11 | 0.92 | 0.07 | 1-9 |
| 048 Independencia - Azueta | 8 / 9 | 0.01 | 0.91 | 6-9 |
| 031 Hamburgo - Insurgentes | 32 / 33 | 0.00 | 0.88 | 26-33 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.83 | 17-23 |
| 119 Turín-Abraham González | 26 / 28 | 0.00 | 0.82 | 23-28 |
| 008 Reforma - General Prim | 1 / 16 | 0.78 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 3 / 16 | 0.61 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (32/32) a 008 (1/16)
2. Llevar **8 bicis** de 114 (21/21) a 118 (3/16)
3. Llevar **6 bicis** de 031 (32/33) a 085 (0/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2181 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
