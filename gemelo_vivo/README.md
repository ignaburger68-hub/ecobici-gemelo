# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 07:18 (hora de Ciudad de México).

## Último pronóstico: 30/12 07:18 a 08:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.0 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.84** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 1.00 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 0 / 11 | 0.95 | 0.00 | 1-6 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.82 | 0.00 | 0-3 |
| 116 Londres-Roma | 1 / 22 | 0.71 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 4 / 15 | 0.58 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 12 / 13 | 0.01 | 0.48 | 5-12 |
| 048 Independencia - Azueta | 3 / 10 | 0.29 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 10 / 33 | 0.20 | 0.00 | 1-10 |
| 119 Turín-Abraham González | 7 / 26 | 0.13 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 3 / 31 | 0.08 | 0.00 | 2-9 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 085 (12/13) a 020 (1/21)
2. Llevar **7 bicis** de 112 (16/20) a 086 (4/15)
3. Llevar **8 bicis** de 255 (28/33) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3071 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.176 | 0.107 |
| Persistencia | 0.166 | 0.090 |
| Persistencia 0/1 | 0.166 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
