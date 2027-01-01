# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 18:14 (hora de Ciudad de México).

## Último pronóstico: 31/12 18:14 a 19:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 1.00 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.99 | 0.00 | 1-9 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 26 | 0.91 | 0.00 | 1-8 |
| 010 Reforma - Ramírez | 1 / 25 | 0.86 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 2 / 12 | 0.79 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 3 / 32 | 0.64 | 0.00 | 0-8 |
| 112 Av. Morelos-Abraham González | 2 / 22 | 0.63 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 4 / 13 | 0.54 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 11 / 12 | 0.01 | 0.48 | 4-11 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 107-108 (35/54) a 118 (0/19)
2. Llevar **11 bicis** de 003 (20/29) a 020 (0/20)
3. Llevar **10 bicis** de 107-108 (35/54) a 270 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3188 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.089 |
| Persistencia 0/1 | 0.162 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
