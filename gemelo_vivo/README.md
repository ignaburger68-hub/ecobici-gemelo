# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 15:32 (hora de Ciudad de México).

## Último pronóstico: 06/12 15:32 a 16:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 24 | 0.99 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.98 | 27-32 |
| 008 Reforma - General Prim | 0 / 17 | 0.98 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.98 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.98 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 11 / 11 | 0.02 | 0.97 | 4-11 |
| 113 General Prim-Versalles | 1 / 15 | 0.80 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.75 | 0.01 | 0-8 |
| 255 José Rosas Moreno-Guillermo  | 1 / 29 | 0.65 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.64 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (32/32) a 115 (0/24)
2. Llevar **6 bicis** de 048 (11/11) a 012 (0/13)
3. Llevar **13 bicis** de 098 (28/30) a 003 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1406 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
