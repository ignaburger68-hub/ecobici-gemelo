# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 15:51 (hora de Ciudad de México).

## Último pronóstico: 23/12 15:51 a 16:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.0 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 25 | 0.99 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.97 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.86 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 16 | 0.82 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 32 / 33 | 0.00 | 0.79 | 23-33 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.74 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.62 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 4 / 25 | 0.55 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 031 (32/33) a 115 (0/25)
2. Llevar **10 bicis** de 117 (25/28) a 026 (0/15)
3. Llevar **10 bicis** de 450 (20/31) a 256 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2609 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.185 | 0.107 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
