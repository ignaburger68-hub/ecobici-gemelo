# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 20:19 (hora de Ciudad de México).

## Último pronóstico: 04/12 20:18 a 21:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 24 | 0.99 | 0.00 | 0-2 |
| 003 Reforma - Insurgentes | 0 / 26 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 17 / 17 | 0.00 | 0.96 | 11-17 |
| 026 Reforma - Versalles | 1 / 12 | 0.95 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 1 / 27 | 0.95 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.84 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 17 | 0.83 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 3 / 27 | 0.76 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 3 / 14 | 0.57 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 14 | 0.55 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 114 (17/17) a 010 (0/24)
2. Llevar **15 bicis** de 098 (20/30) a 003 (0/26)
3. Llevar **14 bicis** de 450 (20/29) a 115 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1282 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
