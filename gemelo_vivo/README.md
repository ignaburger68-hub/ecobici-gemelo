# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 15:55 (hora de Ciudad de México).

## Último pronóstico: 14/12 15:55 a 16:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.0 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 0 / 32 | 0.98 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 0 / 10 | 0.98 | 0.01 | 0-4 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.97 | 23-32 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.97 | 13-20 |
| 010 Reforma - Ramírez | 1 / 24 | 0.94 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.80 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.77 | 0.01 | 0-6 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.74 | 15-23 |
| 117 Londres-Nápoles | 28 / 29 | 0.00 | 0.68 | 16-27 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (20/20) a 010 (1/24)
2. Llevar **17 bicis** de 029 (32/32) a 270 (0/32)
3. Llevar **11 bicis** de 116 (22/23) a 003 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1968 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
