# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 07:29 (hora de Ciudad de México).

## Último pronóstico: 12/12 07:29 a 08:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.7 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 7-10 |
| 107-108 Tolsa-Balderas | 58 / 58 | 0.00 | 0.98 | 53-58 |
| 086 Sullivan-Insurgentes | 2 / 13 | 0.50 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 14 / 15 | 0.00 | 0.42 | 12-15 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.33 | 26-30 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.14 | 0.00 | 1-5 |
| 012 Río Lerma - Villalongín | 11 / 15 | 0.00 | 0.13 | 10-14 |
| 026 Reforma - Versalles | 2 / 13 | 0.13 | 0.00 | 1-6 |
| 020 Reforma- Río Támesis | 4 / 23 | 0.07 | 0.00 | 1-7 |
| 115 Roma-Dinamarca | 3 / 23 | 0.06 | 0.00 | 2-7 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 048 (10/10) a 086 (2/13)
2. Llevar **7 bicis** de 107-108 (58/58) a 114 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1791 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
