# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 17:32 (hora de Ciudad de México).

## Último pronóstico: 10/12 17:32 a 18:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.1 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 13 | 1.00 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.99 | 27-34 |
| 115 Roma-Dinamarca | 4 / 21 | 0.91 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 9 / 10 | 0.10 | 0.91 | 2-9 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.86 | 0.00 | 0-8 |
| 003 Reforma - Insurgentes | 25 / 26 | 0.00 | 0.86 | 20-26 |
| 555 Ribera de San Cosme - Insurg | 25 / 31 | 0.00 | 0.85 | 28-31 |
| 008 Reforma - General Prim | 2 / 14 | 0.80 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 10 / 20 | 0.00 | 0.61 | 13-20 |
| 255 José Rosas Moreno-Guillermo  | 2 / 33 | 0.45 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (34/34) a 115 (4/21)
2. Llevar **11 bicis** de 555 (25/31) a 012 (0/13)
3. Llevar **8 bicis** de 003 (25/26) a 008 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1702 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.207 | 0.085 |
| Persistencia 0/1 | 0.207 | 0.085 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
