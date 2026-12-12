# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 16:07 (hora de Ciudad de México).

## Último pronóstico: 12/12 16:06 a 17:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.5 °C** · lluvia 0.1 mm/h · viento 7 km/h · día fin de semana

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
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.98 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.89 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 1 / 25 | 0.84 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.81 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.77 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 10 | 0.04 | 0.66 | 3-10 |
| 119 Turín-Abraham González | 24 / 27 | 0.00 | 0.65 | 21-27 |
| 118 Liverpool-Dinamarca | 2 / 17 | 0.63 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 15 / 17 | 0.00 | 0.52 | 13-17 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 119 (24/27) a 041 (1/29)
2. Llevar **9 bicis** de 008 (15/17) a 012 (0/14)
3. Llevar **13 bicis** de 555 (29/33) a 115 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1827 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
