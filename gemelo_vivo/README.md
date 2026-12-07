# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 18:10 (hora de Ciudad de México).

## Último pronóstico: 06/12 18:10 a 19:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-5 |
| 116 Londres-Roma | 23 / 23 | 0.00 | 0.95 | 14-22 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.95 | 0.00 | 0-8 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.87 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 3 / 33 | 0.80 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.80 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 29 / 31 | 0.00 | 0.75 | 25-31 |
| 112 Av. Morelos-Abraham González | 4 / 20 | 0.68 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.58 | 8-15 |
| 115 Roma-Dinamarca | 4 / 24 | 0.28 | 0.00 | 1-11 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 029 (29/31) a 031 (3/33)
2. Llevar **10 bicis** de 116 (23/23) a 114 (2/23)
3. Llevar **10 bicis** de 041 (24/29) a 112 (4/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1417 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
