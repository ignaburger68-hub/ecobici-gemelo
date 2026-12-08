# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 21:31 (hora de Ciudad de México).

## Último pronóstico: 07/12 21:31 a 22:31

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
| 115 Roma-Dinamarca | 0 / 23 | 1.00 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 0 / 29 | 0.99 | 0.00 | 0-1 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.99 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 31 / 33 | 0.00 | 0.81 | 26-33 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.81 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 3 / 35 | 0.81 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 15 | 0.67 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 2 / 18 | 0.60 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 5 / 25 | 0.51 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (31/33) a 117 (0/29)
2. Llevar **17 bicis** de 098 (24/30) a 115 (0/23)
3. Llevar **19 bicis** de 255 (28/33) a 031 (3/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1503 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
