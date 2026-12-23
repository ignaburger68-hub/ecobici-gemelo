# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 20:19 (hora de Ciudad de México).

## Último pronóstico: 22/12 20:19 a 21:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 1 / 17 | 0.89 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 16 / 17 | 0.00 | 0.87 | 11-17 |
| 026 Reforma - Versalles | 3 / 14 | 0.39 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 31 / 34 | 0.00 | 0.37 | 23-34 |
| 256 Gómez Farías-Sadi Carnot | 18 / 21 | 0.00 | 0.33 | 13-20 |
| 119 Turín-Abraham González | 23 / 26 | 0.00 | 0.30 | 17-25 |
| 260 Av. Juárez-Balderas | 14 / 21 | 0.00 | 0.26 | 13-21 |
| 048 Independencia - Azueta | 4 / 9 | 0.04 | 0.24 | 2-9 |
| 029 Reforma - Bucareli | 21 / 29 | 0.00 | 0.19 | 19-29 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (16/17) a 010 (0/22)
2. Llevar **10 bicis** de 555 (31/34) a 118 (1/17)
3. Llevar **6 bicis** de 260 (14/21) a 026 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2556 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.108 |
| Persistencia | 0.184 | 0.096 |
| Persistencia 0/1 | 0.184 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
