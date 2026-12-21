# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 18:32 (hora de Ciudad de México).

## Último pronóstico: 20/12 18:32 a 19:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 17 / 17 | 0.00 | 0.97 | 11-17 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.85 | 25-33 |
| 086 Sullivan-Insurgentes | 1 / 12 | 0.81 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.75 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.71 | 4-10 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.69 | 25-30 |
| 263 Sadi Carnot - Gómez Farias | 2 / 26 | 0.67 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 1 / 32 | 0.64 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 3 / 12 | 0.34 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (32/33) a 256 (0/22)
2. Llevar **6 bicis** de 260 (17/17) a 086 (1/12)
3. Llevar **9 bicis** de 117 (29/30) a 263 (2/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2407 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
