# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 07:32 (hora de Ciudad de México).

## Último pronóstico: 29/12 07:32 a 08:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 0 / 23 | 0.98 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 26-30 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.98 | 30-34 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.95 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.66 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 3 / 12 | 0.60 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 9 / 30 | 0.41 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 3 / 9 | 0.34 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 7 / 22 | 0.25 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.25 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (34/34) a 086 (1/17)
2. Llevar **10 bicis** de 098 (30/30) a 116 (0/23)
3. Llevar **13 bicis** de 107-108 (47/56) a 450 (9/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3001 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
