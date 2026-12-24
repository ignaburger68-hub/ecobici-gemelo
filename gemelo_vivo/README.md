# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 14:12 (hora de Ciudad de México).

## Último pronóstico: 24/12 14:11 a 15:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 0 / 12 | 0.98 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 0 / 23 | 0.98 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.98 | 31-34 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.97 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.68 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 8 / 11 | 0.00 | 0.64 | 6-11 |
| 010 Reforma - Ramírez | 3 / 25 | 0.53 | 0.00 | 0-8 |
| 003 Reforma - Insurgentes | 25 / 28 | 0.00 | 0.44 | 22-28 |
| 450 Ramos Arizpe- Av México Teno | 26 / 30 | 0.00 | 0.42 | 24-30 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (34/34) a 114 (0/23)
2. Llevar **5 bicis** de 048 (8/11) a 115 (0/23)
3. Llevar **6 bicis** de 270 (27/31) a 113 (0/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2673 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
