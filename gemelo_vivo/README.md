# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 16:03 (hora de Ciudad de México).

## Último pronóstico: 28/12 16:03 a 17:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.7 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 14 | 0.99 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.99 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 24 | 0.99 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 0 / 25 | 0.98 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.77 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.73 | 24-28 |
| 555 Ribera de San Cosme - Insurg | 3 / 34 | 0.72 | 0.00 | 1-9 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.61 | 8-14 |
| 031 Hamburgo - Insurgentes | 32 / 33 | 0.00 | 0.60 | 24-33 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.60 | 11-18 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 098 (27/28) a 041 (0/24)
2. Llevar **16 bicis** de 029 (27/32) a 555 (3/34)
3. Llevar **14 bicis** de 031 (32/33) a 010 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2965 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
