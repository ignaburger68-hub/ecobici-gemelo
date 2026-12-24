# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 15:23 (hora de Ciudad de México).

## Último pronóstico: 24/12 15:23 a 16:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 14 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 1.00 | 25-30 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 0 / 14 | 0.98 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.95 | 24-33 |
| 026 Reforma - Versalles | 1 / 14 | 0.86 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 2 / 24 | 0.85 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.83 | 27-31 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.82 | 22-26 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.00 | 0.77 | 10-15 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.75 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 450 (30/30) a 118 (0/18)
2. Llevar **14 bicis** de 270 (30/31) a 115 (2/24)
3. Llevar **8 bicis** de 086 (12/15) a 026 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2678 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
