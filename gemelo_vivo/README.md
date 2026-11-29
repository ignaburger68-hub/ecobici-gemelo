# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 17:39 (hora de Ciudad de México).

## Último pronóstico: 29/11 17:39 a 18:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.3 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 1 / 24 | 0.86 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 2 / 30 | 0.86 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 10 | 0.82 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 2 / 20 | 0.81 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 3 / 26 | 0.71 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 2 / 28 | 0.71 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 17 | 0.70 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.69 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 10 | 0.03 | 0.69 | 3-10 |
| 255 José Rosas Moreno-Guillermo  | 2 / 32 | 0.56 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 107-108 (56/59) a 031 (2/30)
2. Llevar **14 bicis** de 029 (28/33) a 041 (3/26)
3. Llevar **11 bicis** de 259 (19/23) a 112 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

915 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
