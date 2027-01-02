# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 22:34 (hora de Ciudad de México).

## Último pronóstico: 01/01 22:34 a 23:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.4 °C** · sin lluvia · viento 1 km/h · día hábil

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
| 012 Río Lerma - Villalongín | 10 / 10 | 0.00 | 0.98 | 7-10 |
| 555 Ribera de San Cosme - Insurg | 1 / 33 | 0.74 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 25 | 0.73 | 0.00 | 0-2 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.70 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 24 | 0.63 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.55 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 24 / 27 | 0.00 | 0.26 | 22-27 |
| 048 Independencia - Azueta | 8 / 10 | 0.01 | 0.10 | 5-9 |
| 020 Reforma- Río Támesis | 15 / 18 | 0.00 | 0.09 | 12-17 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 085 (11/11) a 555 (1/33)
2. Llevar **6 bicis** de 012 (10/10) a 041 (2/24)
3. Llevar **10 bicis** de 450 (24/27) a 010 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3278 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
