# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 13:36 (hora de Ciudad de México).

## Último pronóstico: 16/12 13:36 a 14:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.5 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 1.00 | 0.00 | 0-3 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.97 | 16-22 |
| 010 Reforma - Ramírez | 1 / 23 | 0.84 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.80 | 0.00 | 1-8 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.79 | 13-19 |
| 450 Ramos Arizpe- Av México Teno | 1 / 29 | 0.69 | 0.00 | 1-7 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.60 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 7 / 10 | 0.09 | 0.58 | 2-9 |
| 117 Londres-Nápoles | 26 / 28 | 0.00 | 0.56 | 20-28 |
| 086 Sullivan-Insurgentes | 3 / 13 | 0.55 | 0.02 | 0-8 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (22/22) a 041 (0/26)
2. Llevar **10 bicis** de 118 (18/19) a 010 (1/23)
3. Llevar **8 bicis** de 117 (26/28) a 256 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2100 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.197 | 0.093 |
| Persistencia 0/1 | 0.197 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
