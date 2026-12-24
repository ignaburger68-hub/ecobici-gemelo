# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 19:13 (hora de Ciudad de México).

## Último pronóstico: 23/12 19:13 a 20:13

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
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 31-33 |
| 555 Ribera de San Cosme - Insurg | 28 / 31 | 0.00 | 0.96 | 27-31 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.84 | 10-17 |
| 270 De la República-Ponciano Arr | 27 / 31 | 0.00 | 0.78 | 25-31 |
| 260 Av. Juárez-Balderas | 16 / 21 | 0.00 | 0.77 | 15-21 |
| 048 Independencia - Azueta | 5 / 10 | 0.01 | 0.66 | 5-10 |
| 113 General Prim-Versalles | 4 / 13 | 0.59 | 0.01 | 0-8 |
| 003 Reforma - Insurgentes | 25 / 28 | 0.00 | 0.58 | 20-28 |
| 012 Río Lerma - Villalongín | 3 / 15 | 0.56 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 19 / 22 | 0.00 | 0.41 | 14-22 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (28/31) a 107-108 (24/54)
2. Llevar **14 bicis** de 029 (33/33) a 112 (4/23)
3. Llevar **8 bicis** de 260 (16/21) a 012 (3/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2623 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.185 | 0.108 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
