# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 08:10 (hora de Ciudad de México).

## Último pronóstico: 28/12 08:10 a 09:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 1.00 | 10-13 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 1 / 20 | 0.91 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 4 / 28 | 0.83 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 3 / 10 | 0.69 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.65 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 3 / 17 | 0.63 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.45 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 4 / 35 | 0.44 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 7 / 27 | 0.43 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 026 (13/13) a 256 (0/21)
2. Llevar **8 bicis** de 113 (10/14) a 450 (4/28)
3. Llevar **13 bicis** de 098 (28/31) a 041 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2932 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
