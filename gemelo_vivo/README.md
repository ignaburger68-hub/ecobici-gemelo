# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 08:42 (hora de Ciudad de México).

## Último pronóstico: 18/12 08:41 a 09:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 1.00 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.97 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.95 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.94 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 2 / 11 | 0.91 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.87 | 12-15 |
| 555 Ribera de San Cosme - Insurg | 7 / 34 | 0.82 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 3 / 27 | 0.64 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 6 / 22 | 0.62 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 3 / 15 | 0.62 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (13/15) a 256 (0/23)
2. Llevar **12 bicis** de 114 (15/23) a 086 (1/16)
3. Llevar **17 bicis** de 098 (23/31) a 555 (7/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2223 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.194 | 0.106 |
| Persistencia | 0.191 | 0.096 |
| Persistencia 0/1 | 0.191 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
