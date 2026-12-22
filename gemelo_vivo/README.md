# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 16:29 (hora de Ciudad de México).

## Último pronóstico: 22/12 16:29 a 17:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.2 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.96 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 21 | 0.95 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 13 | 0.91 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 8 / 9 | 0.07 | 0.82 | 1-8 |
| 086 Sullivan-Insurgentes | 14 / 16 | 0.00 | 0.81 | 11-16 |
| 010 Reforma - Ramírez | 3 / 24 | 0.81 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.81 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.76 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 2 / 33 | 0.73 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (14/16) a 041 (1/31)
2. Llevar **9 bicis** de 260 (11/18) a 115 (2/21)
3. Llevar **6 bicis** de 048 (8/9) a 008 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2540 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
