# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 15:21 (hora de Ciudad de México).

## Último pronóstico: 12/12 15:21 a 16:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · lluvia 0.1 mm/h · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.901 | 0.896 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.96 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.95 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.81 | 5-10 |
| 026 Reforma - Versalles | 14 / 15 | 0.00 | 0.77 | 10-15 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.67 | 0.03 | 1-9 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.67 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.65 | 0.00 | 0-8 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.56 | 8-14 |
| 119 Turín-Abraham González | 21 / 28 | 0.00 | 0.40 | 20-28 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 008 (17/17) a 041 (2/29)
2. Llevar **6 bicis** de 026 (14/15) a 085 (0/15)
3. Llevar **5 bicis** de 048 (9/10) a 012 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1824 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
