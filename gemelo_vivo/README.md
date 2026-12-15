# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 19:01 (hora de Ciudad de México).

## Último pronóstico: 14/12 19:01 a 20:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 1.00 | 26-29 |
| 048 Independencia - Azueta | 6 / 6 | 0.03 | 1.00 | 2-6 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 16-19 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 29-33 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 1.00 | 27-30 |
| 270 De la República-Ponciano Arr | 32 / 32 | 0.00 | 1.00 | 28-32 |
| 041 Reforma - Av. de la Repúblic | 28 / 28 | 0.00 | 1.00 | 23-28 |
| 086 Sullivan-Insurgentes | 14 / 14 | 0.00 | 0.99 | 8-14 |
| 098 Emilio Dondé-Av. Balderas | 29 / 29 | 0.00 | 0.99 | 25-29 |
| 263 Sadi Carnot - Gómez Farias | 27 / 27 | 0.00 | 0.99 | 25-27 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (33/33) a 114 (0/23)
2. Llevar **20 bicis** de 029 (29/29) a 117 (1/29)
3. Llevar **15 bicis** de 260 (19/19) a 115 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1981 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.048 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.201 | 0.089 |
| Persistencia 0/1 | 0.201 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
