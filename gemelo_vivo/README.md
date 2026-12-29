# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 09:11 (hora de Ciudad de México).

## Último pronóstico: 29/12 09:11 a 10:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 116 Londres-Roma | 0 / 23 | 0.94 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.89 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 10 / 12 | 0.00 | 0.65 | 8-12 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.62 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 2 / 21 | 0.54 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.42 | 7-14 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.35 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 4 / 32 | 0.30 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 098 (30/30) a 086 (0/17)
2. Llevar **7 bicis** de 085 (10/12) a 256 (1/23)
3. Llevar **5 bicis** de 026 (12/14) a 116 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3008 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.178 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
