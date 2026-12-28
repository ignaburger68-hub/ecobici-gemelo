# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 16:17 (hora de Ciudad de México).

## Último pronóstico: 28/12 16:17 a 17:17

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
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 0 / 9 | 0.98 | 0.02 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.98 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 14 | 0.98 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 0 / 25 | 0.97 | 0.00 | 0-8 |
| 555 Ribera de San Cosme - Insurg | 2 / 34 | 0.90 | 0.00 | 1-10 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.71 | 11-18 |
| 041 Reforma - Av. de la Repúblic | 2 / 24 | 0.71 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.71 | 7-13 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (27/31) a 555 (2/34)
2. Llevar **8 bicis** de 118 (17/18) a 256 (0/21)
3. Llevar **10 bicis** de 098 (27/28) a 003 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2966 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.106 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
