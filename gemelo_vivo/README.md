# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 18:57 (hora de Ciudad de México).

## Último pronóstico: 31/12 18:57 a 19:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.98 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 12 | 0.98 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.97 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 1 / 32 | 0.66 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.63 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 26 | 0.56 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.53 | 0.00 | 0-6 |
| 116 Londres-Roma | 2 / 22 | 0.52 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 003 (23/29) a 020 (0/20)
2. Llevar **6 bicis** de 086 (12/17) a 010 (0/25)
3. Llevar **10 bicis** de 107-108 (36/54) a 112 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3191 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
