# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 18:46 (hora de Ciudad de México).

## Último pronóstico: 20/12 18:46 a 19:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.98 | 5-10 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.72 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.65 | 23-32 |
| 255 José Rosas Moreno-Guillermo  | 1 / 32 | 0.57 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 3 / 22 | 0.53 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 3 / 26 | 0.48 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.46 | 25-31 |
| 012 Río Lerma - Villalongín | 2 / 12 | 0.36 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 4 / 12 | 0.33 | 0.03 | 0-8 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 026 (15/15) a 256 (3/22)
2. Llevar **9 bicis** de 029 (31/33) a 085 (1/14)
3. Llevar **5 bicis** de 048 (10/10) a 263 (3/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2408 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
