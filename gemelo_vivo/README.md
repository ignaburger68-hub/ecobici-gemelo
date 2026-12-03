# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 08:06 (hora de Ciudad de México).

## Último pronóstico: 03/12 08:06 a 09:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 1.00 | 16-18 |
| 115 Roma-Dinamarca | 21 / 22 | 0.00 | 1.00 | 17-22 |
| 555 Ribera de San Cosme - Insurg | 2 / 26 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 7 | 0.98 | 0.13 | 0-4 |
| 026 Reforma - Versalles | 11 / 11 | 0.01 | 0.98 | 7-11 |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.23 | 0.97 | 0-9 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.96 | 0.11 | 0-4 |
| 020 Reforma- Río Támesis | 16 / 16 | 0.03 | 0.96 | 4-15 |
| 256 Gómez Farías-Sadi Carnot | 7 / 18 | 0.87 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 2 / 14 | 0.73 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 115 (21/22) a 555 (2/26)
2. Llevar **11 bicis** de 118 (18/18) a 256 (7/18)
3. Llevar **8 bicis** de 026 (11/11) a 041 (4/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1159 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.107 | 0.039 |
| Sin resincronizar | 0.234 | 0.087 |
| Persistencia | 0.237 | 0.067 |
| Persistencia 0/1 | 0.237 | 0.067 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
