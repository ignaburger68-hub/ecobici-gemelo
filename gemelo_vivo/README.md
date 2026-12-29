# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 06:49 (hora de Ciudad de México).

## Último pronóstico: 29/12 06:49 a 07:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.84** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.86 | 30-34 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.75 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.69 | 0.00 | 0-5 |
| 116 Londres-Roma | 1 / 23 | 0.64 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 5 / 17 | 0.46 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.39 | 8-14 |
| 555 Ribera de San Cosme - Insurg | 10 / 29 | 0.22 | 0.00 | 0-9 |
| 010 Reforma - Ramírez | 3 / 27 | 0.19 | 0.00 | 0-8 |
| 117 Londres-Nápoles | 3 / 31 | 0.17 | 0.00 | 1-7 |
| 048 Independencia - Azueta | 7 / 9 | 0.01 | 0.14 | 3-8 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 029 (33/34) a 086 (5/17)
2. Llevar **6 bicis** de 085 (12/14) a 118 (1/19)
3. Llevar **6 bicis** de 029 (33/34) a 114 (1/19)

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
