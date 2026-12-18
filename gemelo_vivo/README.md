# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 12:15 (hora de Ciudad de México).

## Último pronóstico: 18/12 12:15 a 13:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.94 | 8-14 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.88 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.84 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.70 | 25-30 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.61 | 0.00 | 0-4 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.54 | 16-23 |
| 270 De la República-Ponciano Arr | 4 / 31 | 0.51 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 19 / 21 | 0.00 | 0.51 | 15-21 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 098 (29/30) a 041 (0/30)
2. Llevar **12 bicis** de 116 (21/23) a 020 (0/18)
3. Llevar **7 bicis** de 026 (14/14) a 086 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2238 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.193 | 0.106 |
| Persistencia | 0.190 | 0.096 |
| Persistencia 0/1 | 0.190 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
