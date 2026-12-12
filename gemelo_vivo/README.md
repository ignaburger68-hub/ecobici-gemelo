# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 08:26 (hora de Ciudad de México).

## Último pronóstico: 12/12 08:26 a 09:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.6 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 048 Independencia - Azueta | 0 / 9 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.80 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 58 / 59 | 0.00 | 0.70 | 53-59 |
| 041 Reforma - Av. de la Repúblic | 4 / 29 | 0.54 | 0.00 | 0-8 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.44 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 2 / 37 | 0.43 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 4 / 23 | 0.31 | 0.00 | 1-9 |
| 026 Reforma - Versalles | 4 / 14 | 0.17 | 0.00 | 1-8 |
| 113 General Prim-Versalles | 8 / 13 | 0.00 | 0.16 | 5-12 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 008 (17/17) a 048 (0/9)
2. Llevar **7 bicis** de 107-108 (58/59) a 086 (1/15)
3. Llevar **10 bicis** de 010 (20/27) a 041 (4/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1795 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
