# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 06:21 (hora de Ciudad de México).

## Último pronóstico: 31/12 06:21 a 07:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.4 °C** · sin lluvia · viento 0 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 2 / 23 | 0.46 | 0.00 | 0-3 |
| 116 Londres-Roma | 2 / 21 | 0.42 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 26 / 27 | 0.00 | 0.41 | 24-27 |
| 085 Rosas Moreno - Sullivan | 10 / 12 | 0.00 | 0.38 | 7-12 |
| 010 Reforma - Ramírez | 1 / 26 | 0.36 | 0.00 | 1-11 |
| 086 Sullivan-Insurgentes | 6 / 17 | 0.30 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.27 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 2 / 14 | 0.27 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.23 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 3 / 31 | 0.21 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 085 (10/12) a 086 (6/17)
2. Llevar **6 bicis** de 003 (26/27) a 114 (2/23)
3. Llevar **8 bicis** de 256 (19/21) a 116 (2/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3140 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.163 | 0.090 |
| Persistencia 0/1 | 0.163 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
