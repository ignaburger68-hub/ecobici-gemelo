# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 17:32 (hora de Ciudad de México).

## Último pronóstico: 24/12 17:32 a 18:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.99 | 10-15 |
| 010 Reforma - Ramírez | 0 / 26 | 0.98 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 14 | 0.97 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 0 / 28 | 0.97 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.81 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.76 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 1 / 29 | 0.72 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 26 / 30 | 0.00 | 0.53 | 25-30 |
| 115 Roma-Dinamarca | 3 / 24 | 0.41 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.40 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (15/15) a 026 (0/14)
2. Llevar **12 bicis** de 450 (26/30) a 010 (0/26)
3. Llevar **6 bicis** de 012 (13/15) a 020 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2687 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
