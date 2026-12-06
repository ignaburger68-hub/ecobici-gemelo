# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 22:55 (hora de Ciudad de México).

## Último pronóstico: 05/12 22:55 a 23:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.5 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.99 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 0 / 24 | 0.99 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.69 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 34 / 35 | 0.00 | 0.60 | 32-35 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.54 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.43 | 27-30 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.38 | 26-30 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.38 | 19-23 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.35 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.22 | 16-21 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 029 (34/35) a 010 (0/24)
2. Llevar **8 bicis** de 098 (28/30) a 086 (1/16)
3. Llevar **7 bicis** de 117 (29/30) a 263 (0/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1365 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
