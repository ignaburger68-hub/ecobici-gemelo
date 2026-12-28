# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 16:46 (hora de Ciudad de México).

## Último pronóstico: 28/12 16:46 a 17:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.99 | 26-31 |
| 041 Reforma - Av. de la Repúblic | 0 / 25 | 0.98 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.85 | 23-28 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.77 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 9 | 0.69 | 0.03 | 0-7 |
| 029 Reforma - Bucareli | 30 / 33 | 0.00 | 0.65 | 27-33 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.56 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.54 | 0.05 | 1-11 |
| 085 Rosas Moreno - Sullivan | 3 / 11 | 0.42 | 0.02 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 3 / 34 | 0.28 | 0.00 | 3-18 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 450 (31/31) a 041 (0/25)
2. Llevar **11 bicis** de 029 (30/33) a 256 (1/21)
3. Llevar **4 bicis** de 098 (27/28) a 048 (1/9)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2968 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.106 |
| Persistencia | 0.169 | 0.090 |
| Persistencia 0/1 | 0.169 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
