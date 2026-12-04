# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 13:10 (hora de Ciudad de México).

## Último pronóstico: 04/12 13:10 a 14:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 17 / 17 | 0.00 | 0.99 | 12-17 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 7-12 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-5 |
| 116 Londres-Roma | 18 / 18 | 0.00 | 0.97 | 13-18 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.89 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.83 | 0.00 | 0-8 |
| 031 Hamburgo - Insurgentes | 30 / 31 | 0.00 | 0.83 | 22-31 |
| 255 José Rosas Moreno-Guillermo  | 1 / 29 | 0.82 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 22 / 23 | 0.00 | 0.79 | 15-23 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.77 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 114 (17/17) a 041 (1/29)
2. Llevar **9 bicis** de 116 (18/18) a 086 (0/15)
3. Llevar **7 bicis** de 026 (12/12) a 255 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1252 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.220 | 0.093 |
| Persistencia | 0.222 | 0.077 |
| Persistencia 0/1 | 0.222 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
