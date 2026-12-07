# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 18:24 (hora de Ciudad de México).

## Último pronóstico: 06/12 18:24 a 19:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.98 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.94 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 30 / 31 | 0.00 | 0.87 | 24-31 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.81 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 3 / 33 | 0.76 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 1 / 15 | 0.75 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.72 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.56 | 9-15 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.56 | 0.00 | 0-4 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.36 | 13-22 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (30/31) a 112 (1/20)
2. Llevar **12 bicis** de 041 (24/29) a 031 (3/33)
3. Llevar **7 bicis** de 113 (14/15) a 086 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1418 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
