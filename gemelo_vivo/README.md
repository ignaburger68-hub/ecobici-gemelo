# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 06:00 (hora de Ciudad de México).

## Último pronóstico: 29/11 06:00 a 07:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.6 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 1.00 | 0.00 | 0-0 |
| 020 Reforma- Río Támesis | 0 / 23 | 1.00 | 0.00 | 0-0 |
| 012 Río Lerma - Villalongín | 0 / 10 | 1.00 | 0.00 | 0-1 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 18-21 |
| 270 De la República-Ponciano Arr | 0 / 1 | 0.93 | 0.99 | 1-1 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.35 | 9-11 |
| 086 Sullivan-Insurgentes | 12 / 14 | 0.00 | 0.25 | 8-13 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.12 | 0.00 | 1-5 |
| 119 Turín-Abraham González | 26 / 29 | 0.00 | 0.08 | 25-28 |
| 555 Ribera de San Cosme - Insurg | 22 / 33 | 0.00 | 0.08 | 22-31 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 260 (21/21) a 085 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

869 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
