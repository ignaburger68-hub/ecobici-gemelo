# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 21:51 (hora de Ciudad de México).

## Último pronóstico: 01/01 21:51 a 22:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.99 | 12-17 |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.00 | 0.97 | 7-10 |
| 010 Reforma - Ramírez | 1 / 25 | 0.72 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 1 / 33 | 0.67 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.65 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 22 | 0.54 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.43 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 9 / 11 | 0.00 | 0.32 | 7-11 |
| 450 Ramos Arizpe- Av México Teno | 23 / 27 | 0.00 | 0.23 | 22-27 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (17/17) a 270 (0/30)
2. Llevar **5 bicis** de 012 (10/10) a 010 (1/25)
3. Llevar **9 bicis** de 450 (23/27) a 555 (1/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3275 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
