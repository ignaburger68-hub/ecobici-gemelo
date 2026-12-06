# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 18:24 (hora de Ciudad de México).

## Último pronóstico: 05/12 18:24 a 19:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.7 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 116 Londres-Roma | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 1 / 25 | 0.83 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 3 / 20 | 0.79 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.66 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 2 / 31 | 0.65 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.64 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.63 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 098 (24/30) a 116 (0/16)
2. Llevar **7 bicis** de 260 (16/20) a 026 (0/13)
3. Llevar **11 bicis** de 029 (22/33) a 112 (3/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1346 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
