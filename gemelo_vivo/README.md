# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 19:27 (hora de Ciudad de México).

## Último pronóstico: 25/12 19:27 a 20:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 14 | 0.99 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 2 / 28 | 0.59 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 2 / 53 | 0.45 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 10 / 12 | 0.00 | 0.39 | 8-12 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.34 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 3 / 16 | 0.28 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 3 / 14 | 0.25 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 4 / 14 | 0.15 | 0.00 | 2-9 |
| 010 Reforma - Ramírez | 4 / 25 | 0.14 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 085 (10/12) a 114 (0/23)
2. Llevar **8 bicis** de 116 (15/22) a 026 (0/14)
3. Llevar **10 bicis** de 255 (26/34) a 450 (2/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2766 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.172 | 0.092 |
| Persistencia 0/1 | 0.172 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
