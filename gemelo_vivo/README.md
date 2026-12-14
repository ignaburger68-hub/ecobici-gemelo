# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 07:33 (hora de Ciudad de México).

## Último pronóstico: 14/12 07:33 a 08:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 14-15 |
| 008 Reforma - General Prim | 0 / 16 | 0.98 | 0.00 | 1-8 |
| 010 Reforma - Ramírez | 0 / 24 | 0.97 | 0.00 | 1-12 |
| 260 Av. Juárez-Balderas | 4 / 19 | 0.91 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 26 / 27 | 0.00 | 0.91 | 20-27 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.87 | 0.01 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 26 | 0.78 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 7 / 20 | 0.75 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 3 / 33 | 0.71 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 6 / 26 | 0.69 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 113 (15/15) a 260 (4/19)
2. Llevar **15 bicis** de 029 (26/27) a 041 (4/26)
3. Llevar **13 bicis** de 117 (17/30) a 010 (0/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1933 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
