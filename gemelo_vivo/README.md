# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 10:16 (hora de Ciudad de México).

## Último pronóstico: 29/11 10:16 a 11:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.93** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 1.00 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 0 / 34 | 0.99 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.99 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.88 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 1 / 34 | 0.88 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.85 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 2 / 23 | 0.75 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 2 / 15 | 0.73 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.73 | 6-11 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 270 (30/32) a 041 (2/29)
2. Llevar **6 bicis** de 048 (10/11) a 085 (0/12)
3. Llevar **14 bicis** de 119 (27/28) a 029 (1/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

884 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
