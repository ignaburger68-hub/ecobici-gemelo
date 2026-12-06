# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 17:41 (hora de Ciudad de México).

## Último pronóstico: 06/12 17:41 a 18:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.79 | 26-32 |
| 031 Hamburgo - Insurgentes | 1 / 34 | 0.78 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 1 / 27 | 0.75 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 2 / 16 | 0.57 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 2 / 24 | 0.51 | 0.00 | 0-8 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.49 | 9-15 |
| 255 José Rosas Moreno-Guillermo  | 2 / 29 | 0.41 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 5 / 20 | 0.24 | 0.00 | 0-8 |
| 010 Reforma - Ramírez | 4 / 27 | 0.24 | 0.00 | 1-7 |
| 003 Reforma - Insurgentes | 4 / 29 | 0.20 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (31/32) a 031 (1/34)
2. Llevar **7 bicis** de 113 (13/15) a 117 (1/27)
3. Llevar **8 bicis** de 116 (18/23) a 115 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1415 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
