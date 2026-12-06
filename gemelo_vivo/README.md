# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 18:10 (hora de Ciudad de México).

## Último pronóstico: 05/12 18:09 a 19:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.4 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 21 | 0.98 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.98 | 0.00 | 0-5 |
| 116 Londres-Roma | 1 / 16 | 0.95 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 17 | 0.80 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 1 / 25 | 0.79 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 4 / 19 | 0.78 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 25 | 0.70 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.68 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (25/33) a 116 (1/16)
2. Llevar **9 bicis** de 107-108 (19/22) a 026 (0/13)
3. Llevar **10 bicis** de 098 (25/30) a 020 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1345 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
