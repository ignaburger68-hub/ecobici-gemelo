# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 22:05 (hora de Ciudad de México).

## Último pronóstico: 01/01 22:05 a 23:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 11 / 11 | 0.00 | 0.99 | 9-11 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.00 | 0.98 | 7-10 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.97 | 11-17 |
| 010 Reforma - Ramírez | 1 / 25 | 0.83 | 0.00 | 0-2 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.67 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 2 / 33 | 0.62 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 3 / 23 | 0.41 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 23 / 26 | 0.00 | 0.41 | 21-26 |
| 256 Gómez Farías-Sadi Carnot | 4 / 22 | 0.17 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 085 (11/11) a 270 (0/30)
2. Llevar **7 bicis** de 086 (17/17) a 010 (1/25)
3. Llevar **15 bicis** de 450 (23/26) a 555 (2/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3276 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.172 | 0.106 |
| Persistencia | 0.159 | 0.087 |
| Persistencia 0/1 | 0.159 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
