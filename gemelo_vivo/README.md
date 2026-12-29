# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 17:04 (hora de Ciudad de México).

## Último pronóstico: 29/12 17:04 a 18:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 12 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 14-19 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.96 | 0.00 | 1-11 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.95 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.92 | 7-10 |
| 086 Sullivan-Insurgentes | 11 / 15 | 0.00 | 0.91 | 12-15 |
| 003 Reforma - Insurgentes | 28 / 30 | 0.00 | 0.77 | 24-30 |
| 031 Hamburgo - Insurgentes | 31 / 36 | 0.00 | 0.73 | 30-36 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.54 | 0.01 | 1-9 |
| 260 Av. Juárez-Balderas | 13 / 21 | 0.00 | 0.44 | 13-21 |
| 026 Reforma - Versalles | 11 / 15 | 0.00 | 0.41 | 8-15 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (11/15) a 041 (0/28)
2. Llevar **19 bicis** de 031 (31/36) a 255 (0/33)
3. Llevar **12 bicis** de 003 (28/30) a 010 (4/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3041 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
