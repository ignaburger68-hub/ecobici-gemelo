# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 07:17 (hora de Ciudad de México).

## Último pronóstico: 29/12 07:17 a 08:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.96 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.72 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 32 / 34 | 0.00 | 0.51 | 28-34 |
| 012 Río Lerma - Villalongín | 4 / 12 | 0.40 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 2 / 23 | 0.38 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 10 / 29 | 0.36 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 3 / 9 | 0.33 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.30 | 0.00 | 1-9 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.27 | 25-29 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (32/34) a 086 (1/17)
2. Llevar **11 bicis** de 098 (29/30) a 116 (0/23)
3. Llevar **13 bicis** de 107-108 (48/57) a 450 (10/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3000 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
