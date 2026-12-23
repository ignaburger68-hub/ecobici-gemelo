# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 21:16 (hora de Ciudad de México).

## Último pronóstico: 22/12 21:16 a 22:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.97 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.94 | 17-21 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.85 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 2 / 22 | 0.80 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 2 / 23 | 0.75 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.65 | 7-11 |
| 086 Sullivan-Insurgentes | 16 / 17 | 0.01 | 0.64 | 8-16 |
| 026 Reforma - Versalles | 2 / 14 | 0.64 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.57 | 0.00 | 0-4 |
| 116 Londres-Roma | 17 / 20 | 0.00 | 0.43 | 13-19 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (20/21) a 115 (2/22)
2. Llevar **6 bicis** de 048 (9/11) a 010 (2/23)
3. Llevar **6 bicis** de 086 (16/17) a 118 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2560 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.187 | 0.108 |
| Persistencia | 0.183 | 0.096 |
| Persistencia 0/1 | 0.183 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
