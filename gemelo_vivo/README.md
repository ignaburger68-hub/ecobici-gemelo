# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 18:44 (hora de Ciudad de México).

## Último pronóstico: 29/12 18:44 a 19:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.3 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.77** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 24-28 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 17-20 |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 0.99 | 27-32 |
| 112 Av. Morelos-Abraham González | 22 / 22 | 0.00 | 0.99 | 16-22 |
| 113 General Prim-Versalles | 0 / 15 | 0.98 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 30 / 30 | 0.00 | 0.98 | 24-30 |
| 086 Sullivan-Insurgentes | 14 / 14 | 0.01 | 0.97 | 7-14 |
| 031 Hamburgo - Insurgentes | 36 / 36 | 0.00 | 0.97 | 29-36 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.95 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.88 | 6-10 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 555 (32/32) a 113 (0/15)
2. Llevar **19 bicis** de 450 (28/28) a 255 (0/33)
3. Llevar **15 bicis** de 260 (20/20) a 010 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3048 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
