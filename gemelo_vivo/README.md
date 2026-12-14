# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 07:19 (hora de Ciudad de México).

## Último pronóstico: 14/12 07:19 a 08:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.0 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 13-15 |
| 270 De la República-Ponciano Arr | 0 / 31 | 1.00 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 24 | 0.97 | 0.00 | 1-8 |
| 041 Reforma - Av. de la Repúblic | 1 / 23 | 0.97 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.88 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 5 / 18 | 0.83 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 26 / 27 | 0.00 | 0.79 | 18-27 |
| 260 Av. Juárez-Balderas | 7 / 18 | 0.76 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 3 / 8 | 0.64 | 0.03 | 0-4 |
| 008 Reforma - General Prim | 1 / 17 | 0.61 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 113 (15/15) a 041 (1/23)
2. Llevar **14 bicis** de 029 (26/27) a 010 (1/24)
3. Llevar **13 bicis** de 117 (15/30) a 270 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1932 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
