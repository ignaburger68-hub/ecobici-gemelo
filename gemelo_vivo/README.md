# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 09:40 (hora de Ciudad de México).

## Último pronóstico: 31/12 09:39 a 10:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 0 / 18 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 11 | 0.58 | 0.01 | 0-5 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.51 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 26 | 0.48 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 8 / 10 | 0.00 | 0.47 | 5-10 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.37 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 3 / 31 | 0.24 | 0.00 | 1-7 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.20 | 0.00 | 1-8 |
| 555 Ribera de San Cosme - Insurg | 7 / 34 | 0.17 | 0.00 | 1-10 |
| 115 Roma-Dinamarca | 18 / 24 | 0.00 | 0.09 | 15-23 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 085 (8/10) a 260 (0/18)
2. Llevar **9 bicis** de 115 (18/24) a 041 (2/26)
3. Llevar **3 bicis** de 113 (8/14) a 048 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3152 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
