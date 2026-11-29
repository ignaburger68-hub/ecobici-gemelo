# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 13:51 (hora de Ciudad de México).

## Último pronóstico: 29/11 13:51 a 14:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.98 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 0 / 21 | 0.98 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 12 | 0.89 | 0.01 | 0-6 |
| 003 Reforma - Insurgentes | 2 / 29 | 0.78 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 14 / 15 | 0.01 | 0.75 | 7-15 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.71 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 2 / 32 | 0.60 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 23 / 25 | 0.00 | 0.58 | 16-25 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 260 (14/15) a 115 (0/21)
2. Llevar **9 bicis** de 119 (23/25) a 026 (0/15)
3. Llevar **6 bicis** de 113 (12/15) a 085 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

899 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
