# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 05:58 (hora de Ciudad de México).

## Último pronóstico: 01/12 22:54 a 23:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 020 Reforma- Río Támesis | 0 / 19 | 1.00 | 0.00 | 0-0 |
| 116 Londres-Roma | 0 / 19 | 1.00 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 0 / 14 | 1.00 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 0 / 16 | 0.99 | 0.00 | 0-2 |
| 263 Sadi Carnot - Gómez Farias | 27 / 27 | 0.00 | 0.99 | 21-26 |
| 555 Ribera de San Cosme - Insurg | 30 / 30 | 0.00 | 0.93 | 22-30 |
| 026 Reforma - Versalles | 2 / 12 | 0.78 | 0.00 | 0-2 |
| 008 Reforma - General Prim | 1 / 15 | 0.75 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.72 | 25-28 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (30/30) a 020 (0/19)
2. Llevar **17 bicis** de 263 (27/27) a 003 (0/29)
3. Llevar **13 bicis** de 450 (27/28) a 116 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1083 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.239 | 0.061 |
| Persistencia 0/1 | 0.239 | 0.061 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
