# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 10:39 (hora de Ciudad de México).

## Último pronóstico: 20/12 10:39 a 11:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.96 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.96 | 0.00 | 1-14 |
| 555 Ribera de San Cosme - Insurg | 1 / 32 | 0.86 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.81 | 6-10 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.76 | 0.01 | 0-6 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.71 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.63 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 26 / 31 | 0.00 | 0.46 | 22-31 |
| 010 Reforma - Ramírez | 3 / 23 | 0.43 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (26/31) a 041 (0/29)
2. Llevar **6 bicis** de 048 (9/10) a 020 (0/20)
3. Llevar **7 bicis** de 008 (12/15) a 555 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2374 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
