# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 16:30 (hora de Ciudad de México).

## Último pronóstico: 06/12 16:30 a 17:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 16-21 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.96 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.95 | 0.01 | 1-9 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.70 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 1 / 35 | 0.70 | 0.00 | 1-10 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.69 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.69 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 1 / 29 | 0.66 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 27 / 29 | 0.00 | 0.63 | 23-29 |
| 008 Reforma - General Prim | 1 / 17 | 0.59 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 260 (21/21) a 085 (0/15)
2. Llevar **6 bicis** de 098 (27/29) a 086 (0/16)
3. Llevar **15 bicis** de 029 (28/32) a 031 (1/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1410 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
