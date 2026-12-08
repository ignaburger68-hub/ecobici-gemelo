# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 18:41 (hora de Ciudad de México).

## Último pronóstico: 07/12 18:41 a 19:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 14-19 |
| 010 Reforma - Ramírez | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.99 | 12-21 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.94 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 22 | 0.94 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 8 / 9 | 0.02 | 0.89 | 4-9 |
| 555 Ribera de San Cosme - Insurg | 24 / 32 | 0.00 | 0.87 | 28-32 |
| 114 Lucerna-Abraham González | 3 / 19 | 0.78 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 4 / 12 | 0.57 | 0.02 | 0-5 |
| 118 Liverpool-Dinamarca | 15 / 17 | 0.00 | 0.53 | 8-16 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 260 (19/19) a 115 (1/22)
2. Llevar **18 bicis** de 555 (24/32) a 010 (0/23)
3. Llevar **11 bicis** de 116 (22/22) a 086 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1491 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.094 |
| Persistencia | 0.218 | 0.079 |
| Persistencia 0/1 | 0.218 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
