# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 15:26 (hora de Ciudad de México).

## Último pronóstico: 20/12 15:26 a 16:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 260 Av. Juárez-Balderas | 16 / 16 | 0.00 | 0.99 | 12-16 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 29-33 |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.98 | 5-10 |
| 031 Hamburgo - Insurgentes | 32 / 36 | 0.00 | 0.66 | 30-36 |
| 026 Reforma - Versalles | 1 / 15 | 0.66 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.62 | 0.05 | 1-9 |
| 008 Reforma - General Prim | 1 / 15 | 0.60 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.60 | 0.00 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 1 / 32 | 0.56 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (33/33) a 256 (1/23)
2. Llevar **11 bicis** de 260 (16/16) a 115 (2/24)
3. Llevar **12 bicis** de 118 (17/17) a 255 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2394 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
