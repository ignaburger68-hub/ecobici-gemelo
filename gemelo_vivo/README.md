# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 20:19 (hora de Ciudad de México).

## Último pronóstico: 05/12 20:19 a 21:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.2 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 19 | 0.98 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.98 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 25 | 0.97 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.80 | 16-21 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.78 | 0.00 | 0-9 |
| 115 Roma-Dinamarca | 1 / 24 | 0.77 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.64 | 26-30 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.51 | 0.00 | 0-8 |
| 450 Ramos Arizpe- Av México Teno | 2 / 31 | 0.35 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.24 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (20/21) a 010 (0/25)
2. Llevar **14 bicis** de 117 (29/30) a 041 (1/31)
3. Llevar **11 bicis** de 029 (29/34) a 115 (1/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1354 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
