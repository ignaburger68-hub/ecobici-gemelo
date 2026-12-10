# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 17:47 (hora de Ciudad de México).

## Último pronóstico: 10/12 17:47 a 18:47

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
| 086 Sullivan-Insurgentes | 11 / 11 | 0.09 | 0.99 | 2-11 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.97 | 30-34 |
| 115 Roma-Dinamarca | 1 / 21 | 0.93 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.91 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 23 / 31 | 0.00 | 0.90 | 29-31 |
| 260 Av. Juárez-Balderas | 13 / 20 | 0.00 | 0.82 | 17-20 |
| 003 Reforma - Insurgentes | 25 / 28 | 0.00 | 0.63 | 18-27 |
| 048 Independencia - Azueta | 6 / 9 | 0.05 | 0.62 | 4-9 |
| 026 Reforma - Versalles | 8 / 12 | 0.02 | 0.59 | 5-12 |
| 255 José Rosas Moreno-Guillermo  | 2 / 33 | 0.46 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (23/31) a 115 (1/21)
2. Llevar **10 bicis** de 029 (33/34) a 012 (1/14)
3. Llevar **11 bicis** de 260 (13/20) a 255 (2/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1703 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.206 | 0.085 |
| Persistencia 0/1 | 0.206 | 0.085 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
