# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 16:35 (hora de Ciudad de México).

## Último pronóstico: 12/12 16:35 a 17:35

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
| 115 Roma-Dinamarca | 0 / 25 | 0.99 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 21 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.99 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.98 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.85 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.80 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.80 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.67 | 12-17 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.65 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 10 | 0.03 | 0.62 | 3-10 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 119 (23/25) a 041 (0/29)
2. Llevar **9 bicis** de 008 (16/17) a 115 (0/25)
3. Llevar **11 bicis** de 555 (28/32) a 020 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1829 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
