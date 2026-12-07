# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 19:07 (hora de Ciudad de México).

## Último pronóstico: 06/12 19:07 a 20:07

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
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-5 |
| 116 Londres-Roma | 23 / 23 | 0.00 | 0.98 | 17-23 |
| 029 Reforma - Bucareli | 29 / 30 | 0.00 | 0.77 | 21-30 |
| 048 Independencia - Azueta | 1 / 11 | 0.77 | 0.01 | 0-5 |
| 010 Reforma - Ramírez | 2 / 26 | 0.67 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.62 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 1 / 33 | 0.53 | 0.00 | 2-14 |
| 263 Sadi Carnot - Gómez Farias | 3 / 25 | 0.43 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 16 / 17 | 0.00 | 0.42 | 11-17 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (15/15) a 086 (0/16)
2. Llevar **11 bicis** de 116 (23/23) a 010 (2/26)
3. Llevar **11 bicis** de 029 (29/30) a 003 (4/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1421 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
