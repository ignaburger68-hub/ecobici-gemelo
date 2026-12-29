# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 14:54 (hora de Ciudad de México).

## Último pronóstico: 29/12 14:54 a 15:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 031 Hamburgo - Insurgentes | 37 / 37 | 0.00 | 1.00 | 30-37 |
| 113 General Prim-Versalles | 0 / 15 | 0.98 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 0 / 10 | 0.96 | 0.01 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.85 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.79 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 2 / 34 | 0.74 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 2 / 26 | 0.73 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 21 | 0.72 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 2 / 20 | 0.67 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.65 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 031 (37/37) a 113 (0/15)
2. Llevar **8 bicis** de 029 (27/33) a 085 (1/14)
3. Llevar **14 bicis** de 117 (28/31) a 010 (2/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3032 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
