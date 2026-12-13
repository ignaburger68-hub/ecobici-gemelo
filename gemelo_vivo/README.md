# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 19:41 (hora de Ciudad de México).

## Último pronóstico: 12/12 19:41 a 20:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.6 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.72 | 15-20 |
| 048 Independencia - Azueta | 8 / 9 | 0.02 | 0.70 | 4-9 |
| 041 Reforma - Av. de la Repúblic | 2 / 28 | 0.62 | 0.00 | 1-13 |
| 086 Sullivan-Insurgentes | 3 / 14 | 0.39 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.27 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 9 / 14 | 0.01 | 0.26 | 5-14 |
| 255 José Rosas Moreno-Guillermo  | 2 / 33 | 0.23 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 6 / 26 | 0.13 | 0.00 | 2-11 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (14/14) a 256 (0/18)
2. Llevar **9 bicis** de 116 (19/20) a 041 (2/28)
3. Llevar **4 bicis** de 048 (8/9) a 086 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1842 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
