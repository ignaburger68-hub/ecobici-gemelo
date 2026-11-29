# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 10:30 (hora de Ciudad de México).

## Último pronóstico: 29/11 10:30 a 11:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.5 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 255 José Rosas Moreno-Guillermo  | 0 / 34 | 1.00 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 14 | 0.88 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 26 | 0.87 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 23 | 0.81 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.76 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 3 / 34 | 0.65 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 119 (27/28) a 112 (0/21)
2. Llevar **14 bicis** de 555 (31/33) a 041 (5/29)
3. Llevar **12 bicis** de 270 (28/32) a 020 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

885 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
