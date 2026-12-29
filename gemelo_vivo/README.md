# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 18:40 (hora de Ciudad de México).

## Último pronóstico: 28/12 18:40 a 19:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.84** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.99 | 16-18 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 0.99 | 28-33 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.97 | 27-30 |
| 029 Reforma - Bucareli | 27 / 31 | 0.00 | 0.77 | 26-31 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.71 | 8-15 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.67 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 17 / 21 | 0.00 | 0.65 | 15-21 |
| 008 Reforma - General Prim | 15 / 16 | 0.00 | 0.64 | 9-15 |
| 085 Rosas Moreno - Sullivan | 2 / 11 | 0.60 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 26 | 0.57 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (33/33) a 114 (3/23)
2. Llevar **13 bicis** de 260 (18/18) a 010 (2/26)
3. Llevar **20 bicis** de 450 (29/30) a 107-108 (10/58)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2976 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.107 |
| Persistencia | 0.169 | 0.090 |
| Persistencia 0/1 | 0.169 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
