# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 17:03 (hora de Ciudad de México).

## Último pronóstico: 23/12 17:02 a 18:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.8 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 17 / 19 | 0.00 | 0.99 | 18-19 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.95 | 0.00 | 2-10 |
| 555 Ribera de San Cosme - Insurg | 19 / 31 | 0.00 | 0.87 | 29-31 |
| 117 Londres-Nápoles | 27 / 28 | 0.00 | 0.77 | 20-28 |
| 031 Hamburgo - Insurgentes | 31 / 33 | 0.00 | 0.77 | 26-33 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.77 | 9-14 |
| 029 Reforma - Bucareli | 25 / 33 | 0.00 | 0.76 | 29-33 |
| 450 Ramos Arizpe- Av México Teno | 24 / 31 | 0.00 | 0.74 | 27-31 |
| 020 Reforma- Río Támesis | 18 / 21 | 0.00 | 0.72 | 16-21 |
| 026 Reforma - Versalles | 11 / 13 | 0.01 | 0.70 | 7-13 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (17/19) a 041 (3/30)
2. Llevar **17 bicis** de 555 (19/31) a 263 (0/29)
3. Llevar **19 bicis** de 029 (25/33) a 255 (6/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2614 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.185 | 0.107 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
