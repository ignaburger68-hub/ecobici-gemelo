# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 21:37 (hora de Ciudad de México).

## Último pronóstico: 29/12 21:37 a 22:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.86 | 10-15 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.74 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 28 / 33 | 0.00 | 0.40 | 26-33 |
| 010 Reforma - Ramírez | 4 / 26 | 0.39 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 34 / 37 | 0.00 | 0.28 | 27-36 |
| 003 Reforma - Insurgentes | 26 / 30 | 0.00 | 0.24 | 22-30 |
| 260 Av. Juárez-Balderas | 14 / 21 | 0.00 | 0.16 | 11-20 |
| 450 Ramos Arizpe- Av México Teno | 20 / 30 | 0.00 | 0.15 | 21-30 |
| 048 Independencia - Azueta | 6 / 11 | 0.03 | 0.11 | 3-10 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (14/15) a 114 (0/23)
2. Llevar **15 bicis** de 029 (28/33) a 270 (1/32)
3. Llevar **14 bicis** de 450 (20/30) a 010 (4/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3060 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.166 | 0.090 |
| Persistencia 0/1 | 0.166 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
