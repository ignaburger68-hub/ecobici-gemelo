# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 19:12 (hora de Ciudad de México).

## Último pronóstico: 12/12 19:12 a 20:12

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
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.86 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.81 | 11-14 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.74 | 0.00 | 0-4 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.72 | 14-20 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.64 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 3 / 32 | 0.61 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.60 | 0.00 | 0-8 |
| 260 Av. Juárez-Balderas | 2 / 19 | 0.53 | 0.00 | 1-9 |
| 026 Reforma - Versalles | 10 / 14 | 0.00 | 0.34 | 7-14 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (13/14) a 256 (1/19)
2. Llevar **10 bicis** de 116 (19/20) a 029 (3/32)
3. Llevar **5 bicis** de 026 (10/14) a 086 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1840 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
