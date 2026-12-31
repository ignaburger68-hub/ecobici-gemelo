# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 19:57 (hora de Ciudad de México).

## Último pronóstico: 30/12 19:56 a 20:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 15-20 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 29-33 |
| 003 Reforma - Insurgentes | 27 / 27 | 0.00 | 0.98 | 21-27 |
| 115 Roma-Dinamarca | 23 / 23 | 0.00 | 0.98 | 16-23 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.98 | 6-10 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.97 | 14-16 |
| 255 José Rosas Moreno-Guillermo  | 33 / 33 | 0.00 | 0.96 | 29-33 |
| 270 De la República-Ponciano Arr | 26 / 30 | 0.00 | 0.82 | 27-30 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.66 | 11-15 |
| 031 Hamburgo - Insurgentes | 30 / 34 | 0.00 | 0.57 | 27-34 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 260 (20/20) a 450 (4/26)
2. Llevar **13 bicis** de 086 (15/16) a 010 (5/26)
3. Llevar **13 bicis** de 029 (33/33) a 555 (9/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3124 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.174 | 0.107 |
| Persistencia | 0.164 | 0.090 |
| Persistencia 0/1 | 0.164 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
