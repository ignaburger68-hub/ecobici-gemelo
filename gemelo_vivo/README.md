# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 11:17 (hora de Ciudad de México).

## Último pronóstico: 08/12 11:17 a 12:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 118 Liverpool-Dinamarca | 16 / 16 | 0.00 | 0.99 | 12-16 |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 0.98 | 27-34 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 16 / 16 | 0.00 | 0.98 | 12-16 |
| 117 Londres-Nápoles | 31 / 31 | 0.00 | 0.98 | 26-31 |
| 115 Roma-Dinamarca | 25 / 25 | 0.00 | 0.97 | 19-25 |
| 450 Ramos Arizpe- Av México Teno | 0 / 29 | 0.96 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (14/14) a 041 (0/31)
2. Llevar **13 bicis** de 116 (18/21) a 259 (1/24)
3. Llevar **11 bicis** de 114 (22/23) a 256 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1532 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.214 | 0.080 |
| Persistencia 0/1 | 0.214 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
