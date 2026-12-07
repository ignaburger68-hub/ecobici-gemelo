# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 18:38 (hora de Ciudad de México).

## Último pronóstico: 06/12 18:38 a 19:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.99 | 23-31 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.96 | 11-15 |
| 031 Hamburgo - Insurgentes | 1 / 33 | 0.92 | 0.00 | 1-9 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.92 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.63 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 2 / 29 | 0.58 | 0.00 | 0-9 |
| 118 Liverpool-Dinamarca | 15 / 17 | 0.00 | 0.58 | 11-17 |
| 114 Lucerna-Abraham González | 4 / 23 | 0.46 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 3 / 15 | 0.38 | 0.01 | 0-8 |
| 263 Sadi Carnot - Gómez Farias | 4 / 25 | 0.32 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (31/31) a 031 (1/33)
2. Llevar **9 bicis** de 113 (15/15) a 112 (1/20)
3. Llevar **7 bicis** de 118 (15/17) a 086 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1419 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
