# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 10:02 (hora de Ciudad de México).

## Último pronóstico: 29/11 10:02 a 11:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 23 | 0.99 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.98 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 0 / 34 | 0.98 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.89 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.71 | 7-11 |
| 255 José Rosas Moreno-Guillermo  | 2 / 34 | 0.67 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 26 | 0.66 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.63 | 22-31 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 270 (31/32) a 041 (0/29)
2. Llevar **14 bicis** de 098 (27/30) a 020 (0/23)
3. Llevar **7 bicis** de 048 (10/11) a 029 (0/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

883 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
