# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 07:11 (hora de Ciudad de México).

## Último pronóstico: 29/11 07:11 a 08:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.6 °C** · lluvia 0.1 mm/h · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.53** y las **devoluciones por 0.59** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.901 | 0.896 |
| lluvia previa | llovió en las 3 h previas | 0.743 | 0.789 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.99 | 28-31 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 10 | 0.98 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.67 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.58 | 8-11 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.28 | 27-30 |
| 029 Reforma - Bucareli | 5 / 34 | 0.08 | 0.00 | 2-7 |
| 113 General Prim-Versalles | 11 / 15 | 0.00 | 0.07 | 9-14 |
| 115 Roma-Dinamarca | 19 / 23 | 0.00 | 0.04 | 18-21 |
| 256 Gómez Farías-Sadi Carnot | 6 / 22 | 0.03 | 0.00 | 2-7 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 270 (31/31) a 085 (0/13)
2. Llevar **6 bicis** de 048 (10/11) a 041 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

871 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
