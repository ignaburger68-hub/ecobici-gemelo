# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 15:34 (hora de Ciudad de México).

## Último pronóstico: 28/12 15:34 a 16:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.7 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 25 | 0.98 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.95 | 11-18 |
| 555 Ribera de San Cosme - Insurg | 2 / 34 | 0.88 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 32 / 33 | 0.00 | 0.86 | 24-32 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.84 | 13-19 |
| 008 Reforma - General Prim | 1 / 16 | 0.79 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.62 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.54 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 031 (32/33) a 555 (2/34)
2. Llevar **9 bicis** de 260 (18/19) a 026 (0/14)
3. Llevar **9 bicis** de 118 (18/18) a 010 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2963 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
