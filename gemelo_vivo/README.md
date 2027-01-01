# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 20:38 (hora de Ciudad de México).

## Último pronóstico: 31/12 20:38 a 21:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 26 | 0.65 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 1 / 35 | 0.61 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 12 | 0.54 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 13 / 16 | 0.00 | 0.48 | 11-16 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.45 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 10 / 12 | 0.00 | 0.27 | 8-12 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.22 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 3 / 25 | 0.18 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (13/16) a 256 (0/23)
2. Llevar **5 bicis** de 260 (9/14) a 118 (0/19)
3. Llevar **5 bicis** de 008 (10/12) a 041 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3198 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.088 |
| Persistencia 0/1 | 0.162 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
