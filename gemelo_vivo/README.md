# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 06:57 (hora de Ciudad de México).

## Último pronóstico: 22/12 06:56 a 07:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 17 | 0.98 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.73 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.60 | 6-11 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.55 | 0.00 | 0-8 |
| 117 Londres-Nápoles | 1 / 29 | 0.49 | 0.00 | 1-8 |
| 010 Reforma - Ramírez | 4 / 26 | 0.39 | 0.00 | 0-8 |
| 555 Ribera de San Cosme - Insurg | 16 / 30 | 0.32 | 0.00 | 0-12 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.28 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 3 / 14 | 0.26 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 270 (24/29) a 086 (0/14)
2. Llevar **6 bicis** de 048 (10/11) a 555 (16/30)
3. Llevar **9 bicis** de 003 (25/29) a 010 (4/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2500 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.189 | 0.108 |
| Persistencia | 0.186 | 0.096 |
| Persistencia 0/1 | 0.186 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
