# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 08:35 (hora de Ciudad de México).

## Último pronóstico: 03/12 08:35 a 09:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 1.00 | 11-13 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 9-12 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.99 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.99 | 15-18 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.97 | 0.09 | 0-3 |
| 086 Sullivan-Insurgentes | 2 / 8 | 0.97 | 0.02 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 4 / 29 | 0.94 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 18 / 18 | 0.03 | 0.90 | 5-17 |
| 117 Londres-Nápoles | 20 / 26 | 0.00 | 0.89 | 20-26 |
| 008 Reforma - General Prim | 10 / 14 | 0.00 | 0.74 | 10-14 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 113 (13/13) a 555 (4/29)
2. Llevar **17 bicis** de 117 (20/26) a 256 (1/20)
3. Llevar **14 bicis** de 118 (18/18) a 259 (9/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1161 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.107 | 0.039 |
| Sin resincronizar | 0.233 | 0.087 |
| Persistencia | 0.237 | 0.067 |
| Persistencia 0/1 | 0.237 | 0.067 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
