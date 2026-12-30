# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 07:03 (hora de Ciudad de México).

## Último pronóstico: 30/12 07:03 a 08:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.0 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 116 Londres-Roma | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 13 / 13 | 0.00 | 0.98 | 7-13 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.94 | 0.00 | 1-6 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.75 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 4 / 15 | 0.68 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 3 / 10 | 0.37 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 10 / 33 | 0.23 | 0.00 | 0-9 |
| 117 Londres-Nápoles | 3 / 31 | 0.08 | 0.00 | 2-9 |
| 450 Ramos Arizpe- Av México Teno | 27 / 29 | 0.00 | 0.05 | 13-24 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 085 (13/13) a 086 (4/15)
2. Llevar **9 bicis** de 003 (22/29) a 116 (0/22)
3. Llevar **6 bicis** de 255 (28/33) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3070 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
