# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 08:45 (hora de Ciudad de México).

## Último pronóstico: 21/12 08:45 a 09:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.97 | 0.00 | 0-1 |
| 026 Reforma - Versalles | 14 / 15 | 0.00 | 0.87 | 11-15 |
| 260 Av. Juárez-Balderas | 1 / 21 | 0.85 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.81 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.81 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.77 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 10 / 15 | 0.00 | 0.68 | 11-15 |
| 114 Lucerna-Abraham González | 12 / 23 | 0.00 | 0.55 | 17-23 |
| 450 Ramos Arizpe- Av México Teno | 3 / 31 | 0.38 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 026 (14/15) a 263 (1/29)
2. Llevar **10 bicis** de 114 (12/23) a 256 (0/21)
3. Llevar **8 bicis** de 113 (10/15) a 086 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2437 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.097 |
| Persistencia 0/1 | 0.187 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
