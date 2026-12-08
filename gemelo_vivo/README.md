# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 15:49 (hora de Ciudad de México).

## Último pronóstico: 08/12 15:49 a 16:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.99 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.99 | 17-23 |
| 048 Independencia - Azueta | 0 / 10 | 0.98 | 0.01 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 0 / 28 | 0.98 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 0 / 20 | 0.94 | 0.01 | 1-10 |
| 555 Ribera de San Cosme - Insurg | 1 / 31 | 0.92 | 0.00 | 0-10 |
| 115 Roma-Dinamarca | 23 / 24 | 0.00 | 0.90 | 16-24 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.74 | 17-28 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.01 | 0.70 | 6-13 |
| 020 Reforma- Río Támesis | 18 / 20 | 0.00 | 0.57 | 13-20 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 114 (23/23) a 270 (0/31)
2. Llevar **13 bicis** de 115 (23/24) a 555 (1/31)
3. Llevar **7 bicis** de 098 (27/29) a 048 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1551 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.095 |
| Persistencia | 0.213 | 0.081 |
| Persistencia 0/1 | 0.213 | 0.081 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
