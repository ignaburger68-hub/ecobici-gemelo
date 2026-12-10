# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 18:00 (hora de Ciudad de México).

## Último pronóstico: 09/12 18:00 a 19:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.7 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 19 | 1.00 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 1 / 29 | 1.00 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 13 | 1.00 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 11 | 0.99 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 1 / 16 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 22 | 0.98 | 0.00 | 1-7 |
| 270 De la República-Ponciano Arr | 0 / 27 | 0.98 | 0.00 | 1-9 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.92 | 0.00 | 0-8 |
| 003 Reforma - Insurgentes | 1 / 27 | 0.91 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 12 | 0.91 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (17/19) a 031 (1/29)
2. Llevar **12 bicis** de 116 (19/19) a 115 (1/16)
3. Llevar **16 bicis** de 107-108 (39/54) a 020 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1632 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.211 | 0.082 |
| Persistencia 0/1 | 0.211 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
