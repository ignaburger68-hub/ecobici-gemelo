# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 19:39 (hora de Ciudad de México).

## Último pronóstico: 28/12 19:39 a 20:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.1 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.84** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 29-33 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 0.95 | 17-31 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.00 | 0.77 | 11-15 |
| 031 Hamburgo - Insurgentes | 27 / 30 | 0.00 | 0.67 | 22-29 |
| 098 Emilio Dondé-Av. Balderas | 27 / 29 | 0.00 | 0.61 | 25-29 |
| 010 Reforma - Ramírez | 3 / 27 | 0.55 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 6 / 10 | 0.02 | 0.45 | 4-10 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.43 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.42 | 0.01 | 0-7 |
| 026 Reforma - Versalles | 4 / 13 | 0.41 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (33/33) a 010 (3/27)
2. Llevar **13 bicis** de 555 (33/33) a 107-108 (10/57)
3. Llevar **7 bicis** de 086 (12/15) a 012 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2980 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
