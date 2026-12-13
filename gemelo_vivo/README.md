# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 18:58 (hora de Ciudad de México).

## Último pronóstico: 12/12 18:58 a 19:58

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
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.97 | 10-14 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.81 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 25 | 0.79 | 0.00 | 0-9 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.73 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 2 / 19 | 0.66 | 0.00 | 0-8 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.65 | 0.00 | 0-6 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.62 | 12-20 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.60 | 0.00 | 0-9 |
| 041 Reforma - Av. de la Repúblic | 3 / 28 | 0.53 | 0.00 | 1-13 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (14/14) a 115 (1/25)
2. Llevar **7 bicis** de 116 (19/20) a 085 (0/14)
3. Llevar **6 bicis** de 026 (12/14) a 256 (2/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1839 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
