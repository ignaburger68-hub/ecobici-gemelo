# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 20:39 (hora de Ciudad de México).

## Último pronóstico: 20/12 20:39 a 21:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.98 | 15-17 |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.98 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.83 | 27-33 |
| 041 Reforma - Av. de la Repúblic | 26 / 29 | 0.00 | 0.57 | 21-29 |
| 255 José Rosas Moreno-Guillermo  | 1 / 32 | 0.57 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 10 / 12 | 0.00 | 0.55 | 7-12 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.48 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 12 / 15 | 0.00 | 0.47 | 8-15 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.42 | 27-31 |
| 114 Lucerna-Abraham González | 17 / 19 | 0.00 | 0.36 | 15-19 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (32/33) a 112 (0/20)
2. Llevar **12 bicis** de 041 (26/29) a 255 (1/32)
3. Llevar **5 bicis** de 086 (10/12) a 085 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2416 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
