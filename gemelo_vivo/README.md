# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 19:50 (hora de Ciudad de México).

## Último pronóstico: 16/12 19:50 a 20:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 27 / 27 | 0.00 | 1.00 | 24-27 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 1.00 | 27-32 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 008 Reforma - General Prim | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 12 / 12 | 0.01 | 0.97 | 6-12 |
| 115 Roma-Dinamarca | 0 / 22 | 0.96 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.95 | 18-21 |
| 270 De la República-Ponciano Arr | 27 / 29 | 0.00 | 0.89 | 25-29 |
| 041 Reforma - Av. de la Repúblic | 26 / 29 | 0.00 | 0.89 | 24-29 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.84 | 23-26 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (32/32) a 115 (0/22)
2. Llevar **12 bicis** de 260 (19/21) a 008 (0/15)
3. Llevar **12 bicis** de 041 (26/29) a 114 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2126 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
