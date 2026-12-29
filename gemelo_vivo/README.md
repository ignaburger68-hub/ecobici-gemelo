# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 06:21 (hora de Ciudad de México).

## Último pronóstico: 29/12 06:21 a 07:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 1.00 | 32-34 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 26-30 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.74 | 0.00 | 0-2 |
| 116 Londres-Roma | 1 / 23 | 0.63 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.61 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 1 / 31 | 0.48 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.38 | 9-14 |
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.33 | 4-9 |
| 115 Roma-Dinamarca | 2 / 23 | 0.20 | 0.00 | 1-5 |
| 010 Reforma - Ramírez | 2 / 27 | 0.14 | 0.00 | 2-10 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (34/34) a 118 (1/19)
2. Llevar **6 bicis** de 085 (12/14) a 114 (1/19)
3. Llevar **11 bicis** de 098 (30/30) a 116 (1/23)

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
