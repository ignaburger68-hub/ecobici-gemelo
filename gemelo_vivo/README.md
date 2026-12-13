# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 07:17 (hora de Ciudad de México).

## Último pronóstico: 13/12 07:17 a 08:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.8 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.83 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.81 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 32 / 33 | 0.00 | 0.69 | 26-33 |
| 270 De la República-Ponciano Arr | 30 / 32 | 0.00 | 0.58 | 27-32 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.47 | 21-25 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.30 | 10-15 |
| 256 Gómez Farías-Sadi Carnot | 16 / 18 | 0.00 | 0.15 | 11-17 |
| 020 Reforma- Río Támesis | 4 / 20 | 0.13 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 555 (32/33) a 086 (0/15)
2. Llevar **13 bicis** de 270 (30/32) a 041 (1/28)
3. Llevar **7 bicis** de 113 (12/15) a 010 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1861 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
