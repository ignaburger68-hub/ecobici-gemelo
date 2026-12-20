# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 20:09 (hora de Ciudad de México).

## Último pronóstico: 19/12 20:09 a 21:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.4 °C** · sin lluvia · viento 11 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 1 / 18 | 0.94 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 1 / 22 | 0.92 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 1 / 15 | 0.92 | 0.01 | 0-6 |
| 115 Roma-Dinamarca | 2 / 22 | 0.86 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 3 / 33 | 0.85 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 2 / 20 | 0.83 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 2 / 9 | 0.69 | 0.01 | 0-5 |
| 008 Reforma - General Prim | 4 / 16 | 0.69 | 0.01 | 0-7 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.68 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 5 / 30 | 0.57 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 450 (25/29) a 029 (3/33)
2. Llevar **14 bicis** de 119 (25/29) a 010 (1/22)
3. Llevar **10 bicis** de 118 (15/17) a 260 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2343 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
