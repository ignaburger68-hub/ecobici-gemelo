# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 19:53 (hora de Ciudad de México).

## Último pronóstico: 28/12 19:53 a 20:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.1 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.85** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 28-33 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 0.97 | 19-32 |
| 098 Emilio Dondé-Av. Balderas | 27 / 29 | 0.00 | 0.70 | 26-29 |
| 026 Reforma - Versalles | 2 / 13 | 0.63 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 19 / 21 | 0.00 | 0.59 | 15-21 |
| 003 Reforma - Insurgentes | 28 / 31 | 0.00 | 0.57 | 24-31 |
| 031 Hamburgo - Insurgentes | 26 / 30 | 0.00 | 0.45 | 21-30 |
| 048 Independencia - Azueta | 5 / 8 | 0.05 | 0.42 | 3-8 |
| 260 Av. Juárez-Balderas | 14 / 21 | 0.00 | 0.41 | 13-21 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 086 (15/15) a 010 (6/27)
2. Llevar **7 bicis** de 029 (33/33) a 026 (2/13)
3. Llevar **11 bicis** de 555 (33/33) a 107-108 (9/57)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2981 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
