# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 16:50 (hora de Ciudad de México).

## Último pronóstico: 29/12 16:50 a 17:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 12 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.80 | 0.01 | 0-6 |
| 086 Sullivan-Insurgentes | 10 / 15 | 0.00 | 0.78 | 11-15 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.72 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 32 / 36 | 0.00 | 0.68 | 30-36 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.61 | 0.00 | 1-7 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.55 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 28 | 0.42 | 0.00 | 1-11 |
| 026 Reforma - Versalles | 10 / 15 | 0.01 | 0.41 | 7-15 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.35 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 086 (10/15) a 085 (1/13)
2. Llevar **20 bicis** de 031 (32/36) a 255 (1/33)
3. Llevar **7 bicis** de 048 (10/10) a 118 (2/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3040 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
