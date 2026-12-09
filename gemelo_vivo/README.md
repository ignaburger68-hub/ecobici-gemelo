# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 22:00 (hora de Ciudad de México).

## Último pronóstico: 08/12 22:00 a 23:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 0 / 13 | 1.00 | 0.00 | 0-2 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 20 | 0.99 | 0.00 | 0-2 |
| 008 Reforma - General Prim | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 1 / 29 | 0.98 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 0.97 | 5-9 |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 0.96 | 25-31 |
| 026 Reforma - Versalles | 1 / 12 | 0.93 | 0.00 | 0-1 |
| 117 Londres-Nápoles | 2 / 29 | 0.91 | 0.00 | 0-1 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.73 | 24-28 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (31/31) a 031 (1/29)
2. Llevar **15 bicis** de 450 (27/28) a 117 (2/29)
3. Llevar **10 bicis** de 259 (22/23) a 113 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1577 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.096 |
| Persistencia | 0.213 | 0.083 |
| Persistencia 0/1 | 0.213 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
