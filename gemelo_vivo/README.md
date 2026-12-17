# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 19:36 (hora de Ciudad de México).

## Último pronóstico: 16/12 19:36 a 20:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 28-33 |
| 450 Ramos Arizpe- Av México Teno | 27 / 27 | 0.00 | 1.00 | 24-27 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 18-21 |
| 008 Reforma - General Prim | 0 / 15 | 0.99 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 29 / 29 | 0.00 | 0.99 | 25-29 |
| 555 Ribera de San Cosme - Insurg | 33 / 34 | 0.00 | 0.99 | 31-34 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.98 | 11-16 |
| 041 Reforma - Av. de la Repúblic | 28 / 29 | 0.00 | 0.97 | 26-29 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.87 | 23-26 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.85 | 6-10 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (33/34) a 008 (0/15)
2. Llevar **14 bicis** de 029 (33/33) a 115 (1/22)
3. Llevar **12 bicis** de 041 (28/29) a 114 (2/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2125 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.197 | 0.094 |
| Persistencia 0/1 | 0.197 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
