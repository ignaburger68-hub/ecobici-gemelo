# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 06:08 (hora de Ciudad de México).

## Último pronóstico: 14/12 06:08 a 07:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 27 / 27 | 0.00 | 1.00 | 25-27 |
| 003 Reforma - Insurgentes | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 0 / 25 | 0.98 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 10 | 0.96 | 0.02 | 1-6 |
| 010 Reforma - Ramírez | 0 / 24 | 0.88 | 0.01 | 2-13 |
| 256 Gómez Farías-Sadi Carnot | 4 / 18 | 0.66 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 22 | 0.55 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 30 / 31 | 0.00 | 0.41 | 26-31 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (27/27) a 086 (0/14)
2. Llevar **6 bicis** de 012 (9/13) a 008 (0/17)
3. Llevar **9 bicis** de 450 (30/31) a 256 (4/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1930 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
