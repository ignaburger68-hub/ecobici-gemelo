# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 07:56 (hora de Ciudad de México).

## Último pronóstico: 08/12 07:56 a 08:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.97 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 7 / 29 | 0.76 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 3 / 31 | 0.74 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 12 / 20 | 0.56 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 10 / 13 | 0.00 | 0.54 | 8-13 |
| 270 De la República-Ponciano Arr | 11 / 31 | 0.54 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 5 / 13 | 0.52 | 0.03 | 0-8 |
| 085 Rosas Moreno - Sullivan | 8 / 12 | 0.41 | 0.04 | 0-8 |
| 260 Av. Juárez-Balderas | 8 / 20 | 0.41 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 118 (15/15) a 041 (1/30)
2. Llevar **8 bicis** de 026 (10/13) a 555 (7/29)
3. Llevar **9 bicis** de 115 (11/24) a 003 (3/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1518 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.044 |
| Sin resincronizar | 0.214 | 0.093 |
| Persistencia | 0.215 | 0.079 |
| Persistencia 0/1 | 0.215 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
