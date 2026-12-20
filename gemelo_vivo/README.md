# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 15:54 (hora de Ciudad de México).

## Último pronóstico: 20/12 15:54 a 16:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 31 / 31 | 0.00 | 0.98 | 26-31 |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.97 | 5-10 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.96 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.81 | 29-33 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.78 | 12-17 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.68 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 1 / 15 | 0.66 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.62 | 26-31 |
| 008 Reforma - General Prim | 1 / 15 | 0.58 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 22 / 28 | 0.00 | 0.49 | 20-28 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (31/33) a 256 (0/22)
2. Llevar **8 bicis** de 098 (31/31) a 026 (1/15)
3. Llevar **5 bicis** de 048 (10/10) a 085 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2396 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
