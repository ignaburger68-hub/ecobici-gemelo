# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 07:04 (hora de Ciudad de México).

## Último pronóstico: 26/12 07:04 a 08:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.3 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 1.00 | 0.00 | 0-1 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 1.00 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.74 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.60 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.42 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 14 | 0.38 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 3 / 33 | 0.34 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 2 / 9 | 0.24 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 3 / 24 | 0.14 | 0.00 | 1-5 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.12 | 11-15 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 031 (32/35) a 256 (0/23)
2. Llevar **7 bicis** de 012 (12/15) a 114 (0/23)
3. Llevar **7 bicis** de 116 (19/22) a 086 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2785 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
