# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 19:27 (hora de Ciudad de México).

## Último pronóstico: 23/12 19:27 a 20:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 1.00 | 26-31 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 29-33 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.96 | 17-21 |
| 020 Reforma- Río Támesis | 21 / 22 | 0.00 | 0.85 | 16-22 |
| 048 Independencia - Azueta | 7 / 10 | 0.00 | 0.85 | 6-10 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.79 | 12-17 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.74 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 25 / 27 | 0.00 | 0.72 | 20-27 |
| 113 General Prim-Versalles | 2 / 14 | 0.58 | 0.00 | 0-8 |
| 270 De la República-Ponciano Arr | 23 / 30 | 0.00 | 0.55 | 23-30 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (31/31) a 256 (1/22)
2. Llevar **15 bicis** de 029 (33/33) a 112 (4/23)
3. Llevar **15 bicis** de 260 (19/21) a 263 (3/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2624 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.185 | 0.108 |
| Persistencia | 0.180 | 0.095 |
| Persistencia 0/1 | 0.180 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
