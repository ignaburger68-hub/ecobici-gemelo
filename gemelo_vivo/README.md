# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 19:41 (hora de Ciudad de México).

## Último pronóstico: 23/12 19:41 a 20:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 29-33 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 7-10 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 18-21 |
| 020 Reforma- Río Támesis | 22 / 22 | 0.00 | 0.96 | 17-22 |
| 086 Sullivan-Insurgentes | 16 / 17 | 0.00 | 0.92 | 14-17 |
| 113 General Prim-Versalles | 2 / 14 | 0.40 | 0.00 | 0-8 |
| 003 Reforma - Insurgentes | 24 / 28 | 0.00 | 0.39 | 21-28 |
| 270 De la República-Ponciano Arr | 25 / 31 | 0.00 | 0.37 | 23-31 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.36 | 0.00 | 1-8 |
| 026 Reforma - Versalles | 4 / 13 | 0.33 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (33/33) a 112 (4/22)
2. Llevar **12 bicis** de 260 (21/21) a 256 (3/22)
3. Llevar **11 bicis** de 086 (16/17) a 098 (5/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2625 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
