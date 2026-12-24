# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 13:43 (hora de Ciudad de México).

## Último pronóstico: 24/12 13:43 a 14:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 7-11 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.84 | 27-32 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.77 | 24-27 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.77 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 2 / 14 | 0.50 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 31 / 34 | 0.00 | 0.48 | 26-34 |
| 116 Londres-Roma | 3 / 23 | 0.46 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.45 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 3 / 26 | 0.35 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 3 / 22 | 0.27 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 270 (31/32) a 114 (1/23)
2. Llevar **6 bicis** de 048 (11/11) a 041 (4/30)
3. Llevar **9 bicis** de 259 (26/27) a 116 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2671 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.107 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
