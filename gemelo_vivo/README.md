# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 09:12 (hora de Ciudad de México).

## Último pronóstico: 13/12 09:12 a 10:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.8 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.98 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.97 | 9-15 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.92 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 26 | 0.81 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.80 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 32 / 33 | 0.00 | 0.74 | 26-33 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.71 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.51 | 19-25 |
| 026 Reforma - Versalles | 3 / 13 | 0.45 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 4 / 14 | 0.41 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (32/33) a 041 (0/28)
2. Llevar **10 bicis** de 113 (15/15) a 020 (1/19)
3. Llevar **13 bicis** de 259 (24/25) a 010 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1869 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
