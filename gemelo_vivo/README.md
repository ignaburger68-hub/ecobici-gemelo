# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 07:43 (hora de Ciudad de México).

## Último pronóstico: 12/12 07:43 a 08:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.6 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 8-11 |
| 107-108 Tolsa-Balderas | 58 / 58 | 0.00 | 0.97 | 54-58 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.52 | 14-17 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.49 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 11 / 15 | 0.00 | 0.14 | 9-14 |
| 020 Reforma- Río Támesis | 4 / 23 | 0.10 | 0.00 | 1-7 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.09 | 25-29 |
| 026 Reforma - Versalles | 3 / 14 | 0.05 | 0.00 | 2-7 |
| 041 Reforma - Av. de la Repúblic | 7 / 31 | 0.04 | 0.00 | 3-11 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (11/11) a 114 (0/23)
2. Llevar **5 bicis** de 107-108 (58/58) a 086 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1792 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
