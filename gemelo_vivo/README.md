# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 08:38 (hora de Ciudad de México).

## Último pronóstico: 17/12 08:38 a 09:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 12-14 |
| 020 Reforma- Río Támesis | 0 / 21 | 0.99 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 13-19 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.99 | 0.00 | 0-8 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.97 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.97 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.95 | 28-30 |
| 256 Gómez Farías-Sadi Carnot | 3 / 22 | 0.84 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.78 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 3 / 26 | 0.60 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 117 (29/30) a 020 (0/21)
2. Llevar **12 bicis** de 113 (14/14) a 086 (1/16)
3. Llevar **10 bicis** de 118 (19/19) a 012 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2151 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.198 | 0.104 |
| Persistencia | 0.195 | 0.095 |
| Persistencia 0/1 | 0.195 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
