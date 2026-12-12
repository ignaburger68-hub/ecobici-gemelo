# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 16:49 (hora de Ciudad de México).

## Último pronóstico: 12/12 16:49 a 17:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.0 °C** · lluvia 0.1 mm/h · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.901 | 0.896 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 25 | 0.98 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 16 / 16 | 0.00 | 0.98 | 10-16 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.89 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.79 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 25 / 26 | 0.00 | 0.74 | 19-26 |
| 450 Ramos Arizpe- Av México Teno | 3 / 31 | 0.68 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 3 / 31 | 0.59 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 2 / 18 | 0.52 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 119 (25/26) a 115 (0/25)
2. Llevar **9 bicis** de 008 (16/16) a 041 (1/29)
3. Llevar **9 bicis** de 555 (27/33) a 012 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1830 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
