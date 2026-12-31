# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 10:52 (hora de Ciudad de México).

## Último pronóstico: 31/12 10:52 a 11:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 1.00 | 12-15 |
| 048 Independencia - Azueta | 0 / 11 | 0.97 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.95 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 27 / 28 | 0.00 | 0.77 | 24-28 |
| 031 Hamburgo - Insurgentes | 29 / 36 | 0.00 | 0.37 | 28-36 |
| 041 Reforma - Av. de la Repúblic | 5 / 30 | 0.35 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 29 / 34 | 0.00 | 0.34 | 27-34 |
| 085 Rosas Moreno - Sullivan | 9 / 12 | 0.00 | 0.27 | 5-12 |
| 270 De la República-Ponciano Arr | 4 / 31 | 0.25 | 0.00 | 0-9 |
| 259 Tómas Alva Edison-Ponciano A | 3 / 26 | 0.23 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 012 (15/15) a 048 (0/11)
2. Llevar **9 bicis** de 003 (27/28) a 114 (0/23)
3. Llevar **13 bicis** de 031 (29/36) a 041 (5/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3157 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.090 |
| Persistencia 0/1 | 0.162 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
