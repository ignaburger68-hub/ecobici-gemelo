# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 09:25 (hora de Ciudad de México).

## Último pronóstico: 31/12 09:25 a 10:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 0 / 18 | 1.00 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 26 | 0.62 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 11 | 0.60 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.54 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.48 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 8 / 10 | 0.00 | 0.36 | 4-10 |
| 113 General Prim-Versalles | 10 / 14 | 0.00 | 0.27 | 8-14 |
| 112 Av. Morelos-Abraham González | 4 / 23 | 0.26 | 0.00 | 1-7 |
| 555 Ribera de San Cosme - Insurg | 6 / 34 | 0.25 | 0.00 | 0-8 |
| 270 De la República-Ponciano Arr | 3 / 31 | 0.25 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 113 (10/14) a 260 (0/18)
2. Llevar **4 bicis** de 085 (8/10) a 041 (1/26)
3. Llevar **7 bicis** de 115 (18/24) a 086 (3/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3151 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
