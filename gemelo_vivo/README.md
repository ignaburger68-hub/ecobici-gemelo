# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 19:02 (hora de Ciudad de México).

## Último pronóstico: 01/12 19:01 a 20:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 0 / 14 | 1.00 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 13 | 1.00 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 29 / 30 | 0.00 | 0.99 | 22-30 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.01 | 0-8 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.99 | 0.00 | 0-8 |
| 117 Londres-Nápoles | 0 / 26 | 0.99 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 0 / 22 | 0.99 | 0.00 | 1-10 |
| 008 Reforma - General Prim | 0 / 13 | 0.99 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 0 / 11 | 0.99 | 0.01 | 0-6 |
| 115 Roma-Dinamarca | 0 / 23 | 0.99 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/30) a 115 (0/23)
2. Llevar **13 bicis** de 029 (29/30) a 113 (0/14)
3. Llevar **12 bicis** de 260 (15/16) a 119 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1063 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.236 | 0.081 |
| Persistencia | 0.239 | 0.059 |
| Persistencia 0/1 | 0.239 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
