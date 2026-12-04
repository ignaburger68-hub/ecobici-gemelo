# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 11:30 (hora de Ciudad de México).

## Último pronóstico: 04/12 11:30 a 12:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 8-12 |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 0.98 | 7-11 |
| 115 Roma-Dinamarca | 23 / 23 | 0.00 | 0.98 | 17-23 |
| 116 Londres-Roma | 17 / 18 | 0.00 | 0.94 | 15-18 |
| 255 José Rosas Moreno-Guillermo  | 1 / 31 | 0.85 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.79 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 28 / 31 | 0.00 | 0.54 | 24-31 |
| 029 Reforma - Bucareli | 25 / 28 | 0.00 | 0.47 | 21-28 |
| 003 Reforma - Insurgentes | 2 / 29 | 0.41 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (17/18) a 255 (1/31)
2. Llevar **7 bicis** de 113 (11/11) a 256 (1/20)
3. Llevar **7 bicis** de 026 (12/12) a 263 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1245 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.220 | 0.092 |
| Persistencia | 0.223 | 0.077 |
| Persistencia 0/1 | 0.223 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
