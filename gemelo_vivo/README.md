# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 07:32 (hora de Ciudad de México).

## Último pronóstico: 30/12 07:32 a 08:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 13 / 13 | 0.00 | 0.98 | 8-13 |
| 012 Río Lerma - Villalongín | 0 / 10 | 0.95 | 0.01 | 1-6 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.80 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.62 | 0.00 | 0-5 |
| 116 Londres-Roma | 1 / 22 | 0.57 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 2 / 10 | 0.49 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 10 / 15 | 0.00 | 0.27 | 9-15 |
| 119 Turín-Abraham González | 6 / 26 | 0.17 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 16 / 20 | 0.00 | 0.10 | 13-19 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 085 (13/13) a 020 (1/21)
2. Llevar **7 bicis** de 113 (10/15) a 086 (3/15)
3. Llevar **4 bicis** de 026 (8/14) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3072 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.176 | 0.107 |
| Persistencia | 0.166 | 0.090 |
| Persistencia 0/1 | 0.166 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
