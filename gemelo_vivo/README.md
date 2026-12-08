# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 22:00 (hora de Ciudad de México).

## Último pronóstico: 07/12 21:59 a 22:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 031 Hamburgo - Insurgentes | 0 / 35 | 1.00 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.99 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.99 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 2 / 26 | 0.85 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 1 / 18 | 0.84 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.80 | 26-30 |
| 555 Ribera de San Cosme - Insurg | 32 / 33 | 0.00 | 0.79 | 26-33 |
| 008 Reforma - General Prim | 1 / 15 | 0.72 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 2 / 23 | 0.69 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (32/33) a 031 (0/35)
2. Llevar **18 bicis** de 098 (29/30) a 117 (0/29)
3. Llevar **11 bicis** de 255 (29/32) a 012 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1505 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.216 | 0.094 |
| Persistencia | 0.217 | 0.079 |
| Persistencia 0/1 | 0.217 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
