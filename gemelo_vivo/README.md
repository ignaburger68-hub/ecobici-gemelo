# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 06:06 (hora de Ciudad de México).

## Último pronóstico: 29/12 06:06 a 07:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 1.00 | 33-34 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.71 | 0.00 | 0-1 |
| 117 Londres-Nápoles | 1 / 31 | 0.38 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.32 | 5-9 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.31 | 0.00 | 0-4 |
| 116 Londres-Roma | 2 / 23 | 0.28 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.20 | 26-29 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.14 | 8-13 |
| 010 Reforma - Ramírez | 2 / 27 | 0.12 | 0.00 | 2-9 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.09 | 13-19 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 029 (34/34) a 114 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2998 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.178 | 0.107 |
| Persistencia | 0.168 | 0.091 |
| Persistencia 0/1 | 0.168 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
