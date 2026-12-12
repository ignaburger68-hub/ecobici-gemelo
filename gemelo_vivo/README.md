# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 17:18 (hora de Ciudad de México).

## Último pronóstico: 12/12 17:17 a 18:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.0 °C** · lluvia 0.1 mm/h · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.84** y las **devoluciones por 0.87** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.901 | 0.896 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 25 | 0.98 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.98 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 1 / 31 | 0.91 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.90 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 3 / 31 | 0.87 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 3 / 30 | 0.83 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 10 | 0.08 | 0.63 | 2-9 |
| 270 De la República-Ponciano Arr | 11 / 32 | 0.61 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 107-108 (42/59) a 041 (2/29)
2. Llevar **12 bicis** de 107-108 (42/59) a 115 (0/25)
3. Llevar **9 bicis** de 098 (23/29) a 012 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1832 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
