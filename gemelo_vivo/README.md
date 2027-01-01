# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 20:52 (hora de Ciudad de México).

## Último pronóstico: 31/12 20:52 a 21:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.98 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 1 / 35 | 0.66 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 12 | 0.62 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.56 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.50 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 2 / 25 | 0.45 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.44 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.36 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 14 / 17 | 0.00 | 0.26 | 12-17 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (14/17) a 041 (0/26)
2. Llevar **4 bicis** de 260 (8/14) a 118 (0/19)
3. Llevar **9 bicis** de 555 (22/33) a 031 (1/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3199 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
