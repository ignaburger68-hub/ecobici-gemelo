# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 15:37 (hora de Ciudad de México).

## Último pronóstico: 29/12 15:37 a 16:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.3 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 0 / 14 | 0.97 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 1 / 34 | 0.85 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.81 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 2 / 13 | 0.81 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.77 | 0.00 | 1-8 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.73 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 26 | 0.69 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.66 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 28 | 0.60 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (30/33) a 116 (0/22)
2. Llevar **15 bicis** de 031 (33/36) a 555 (5/33)
3. Llevar **14 bicis** de 117 (28/31) a 255 (1/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3035 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
