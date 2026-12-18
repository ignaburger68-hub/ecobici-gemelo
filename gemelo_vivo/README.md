# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 08:27 (hora de Ciudad de México).

## Último pronóstico: 18/12 08:27 a 09:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 14 | 1.00 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 0 / 11 | 1.00 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.98 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 3 / 15 | 0.90 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 3 / 19 | 0.88 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 6 / 34 | 0.83 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 5 / 23 | 0.79 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 15 | 0.74 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 10 / 14 | 0.00 | 0.70 | 10-14 |
| 041 Reforma - Av. de la Repúblic | 6 / 32 | 0.60 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (10/14) a 086 (1/17)
2. Llevar **10 bicis** de 114 (13/23) a 012 (0/14)
3. Llevar **9 bicis** de 118 (13/18) a 048 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2222 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
