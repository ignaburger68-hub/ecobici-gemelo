# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 16:21 (hora de Ciudad de México).

## Último pronóstico: 29/12 16:21 a 17:21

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
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.89 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 1 / 15 | 0.88 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.86 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.81 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 17 | 0.76 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 14 | 0.75 | 0.01 | 0-7 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.66 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 7 / 33 | 0.64 | 0.00 | 1-11 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 003 (22/30) a 041 (1/28)
2. Llevar **8 bicis** de 117 (27/31) a 085 (0/13)
3. Llevar **10 bicis** de 031 (26/35) a 118 (2/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3038 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
