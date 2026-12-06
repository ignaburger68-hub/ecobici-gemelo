# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 18:54 (hora de Ciudad de México).

## Último pronóstico: 05/12 18:54 a 19:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.98 | 14-20 |
| 048 Independencia - Azueta | 10 / 11 | 0.01 | 0.80 | 5-11 |
| 263 Sadi Carnot - Gómez Farias | 2 / 26 | 0.70 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.70 | 0.00 | 0-3 |
| 116 Londres-Roma | 3 / 17 | 0.59 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.58 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 4 / 25 | 0.51 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 3 / 29 | 0.45 | 0.00 | 1-11 |
| 026 Reforma - Versalles | 3 / 13 | 0.42 | 0.02 | 0-9 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (20/20) a 010 (0/25)
2. Llevar **5 bicis** de 048 (10/11) a 256 (2/19)
3. Llevar **9 bicis** de 029 (25/33) a 263 (2/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1348 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
