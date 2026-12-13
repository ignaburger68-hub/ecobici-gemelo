# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 19:27 (hora de Ciudad de México).

## Último pronóstico: 12/12 19:27 a 20:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.1 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.77 | 15-20 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.76 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.72 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 7 / 9 | 0.03 | 0.54 | 3-9 |
| 029 Reforma - Bucareli | 3 / 32 | 0.52 | 0.00 | 0-9 |
| 026 Reforma - Versalles | 9 / 14 | 0.01 | 0.28 | 6-14 |
| 115 Roma-Dinamarca | 3 / 25 | 0.24 | 0.00 | 1-11 |
| 450 Ramos Arizpe- Av México Teno | 3 / 31 | 0.21 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (14/14) a 029 (3/32)
2. Llevar **6 bicis** de 116 (19/20) a 086 (1/14)
3. Llevar **4 bicis** de 048 (7/9) a 256 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1841 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
