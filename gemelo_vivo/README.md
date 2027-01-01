# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 21:35 (hora de Ciudad de México).

## Último pronóstico: 31/12 21:35 a 22:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.99 | 0.00 | 0-2 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 26 | 0.98 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.67 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.67 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 12 | 0.61 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.59 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.42 | 12-17 |
| 263 Sadi Carnot - Gómez Farias | 2 / 26 | 0.24 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (15/17) a 041 (0/26)
2. Llevar **8 bicis** de 003 (16/30) a 010 (0/25)
3. Llevar **5 bicis** de 008 (9/12) a 020 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3202 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.173 | 0.106 |
| Persistencia | 0.162 | 0.088 |
| Persistencia 0/1 | 0.162 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
