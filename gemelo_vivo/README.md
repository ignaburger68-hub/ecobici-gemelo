# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 07:42 (hora de Ciudad de México).

## Último pronóstico: 07/12 07:42 a 08:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 0 / 22 | 0.98 | 0.00 | 1-12 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.97 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 2 / 29 | 0.97 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 15 / 17 | 0.00 | 0.88 | 14-17 |
| 263 Sadi Carnot - Gómez Farias | 3 / 25 | 0.82 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.81 | 0.00 | 1-6 |
| 026 Reforma - Versalles | 1 / 13 | 0.78 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 6 / 18 | 0.77 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 7 / 29 | 0.73 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 4 / 16 | 0.72 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 118 (15/17) a 555 (2/29)
2. Llevar **10 bicis** de 117 (12/27) a 041 (1/27)
3. Llevar **7 bicis** de 113 (8/15) a 256 (6/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1445 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
