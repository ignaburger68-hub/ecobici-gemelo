# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 20:33 (hora de Ciudad de México).

## Último pronóstico: 04/12 20:33 a 21:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.5 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 1 / 24 | 0.95 | 0.00 | 0-2 |
| 003 Reforma - Insurgentes | 1 / 26 | 0.95 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 14 | 0.79 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 2 / 20 | 0.79 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 3 / 27 | 0.76 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 17 | 0.74 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 3 / 27 | 0.72 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 4 / 15 | 0.67 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 3 / 14 | 0.51 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 098 (22/30) a 010 (1/24)
2. Llevar **9 bicis** de 114 (15/17) a 026 (0/13)
3. Llevar **14 bicis** de 450 (21/29) a 003 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1283 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.219 | 0.096 |
| Persistencia | 0.221 | 0.080 |
| Persistencia 0/1 | 0.221 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
