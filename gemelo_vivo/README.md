# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 17:55 (hora de Ciudad de México).

## Último pronóstico: 15/12 17:54 a 18:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.4 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.85** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 17-19 |
| 555 Ribera de San Cosme - Insurg | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.03 | 1.00 | 6-15 |
| 031 Hamburgo - Insurgentes | 0 / 33 | 0.99 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 0 / 16 | 0.97 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 27 / 29 | 0.00 | 0.96 | 28-29 |
| 020 Reforma- Río Támesis | 1 / 17 | 0.95 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.94 | 27-32 |
| 010 Reforma - Ramírez | 1 / 22 | 0.87 | 0.00 | 2-11 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.86 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/29) a 031 (0/33)
2. Llevar **14 bicis** de 260 (19/19) a 020 (1/17)
3. Llevar **13 bicis** de 450 (27/29) a 010 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2047 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
