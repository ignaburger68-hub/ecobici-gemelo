# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 15:46 (hora de Ciudad de México).

## Último pronóstico: 22/12 15:46 a 16:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.1 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 0.98 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 0 / 31 | 0.97 | 0.00 | 1-10 |
| 115 Roma-Dinamarca | 1 / 22 | 0.95 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 1 / 32 | 0.81 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 14 / 16 | 0.00 | 0.78 | 9-16 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.76 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.70 | 11-18 |
| 048 Independencia - Azueta | 7 / 9 | 0.05 | 0.68 | 4-9 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.66 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (14/16) a 115 (1/22)
2. Llevar **10 bicis** de 260 (17/18) a 555 (0/31)
3. Llevar **13 bicis** de 119 (23/28) a 041 (0/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2537 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
