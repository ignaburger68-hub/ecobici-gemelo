# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 18:47 (hora de Ciudad de México).

## Último pronóstico: 30/11 18:47 a 19:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.5 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 32 / 34 | 0.00 | 0.98 | 29-34 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.97 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.96 | 0.00 | 1-10 |
| 117 Londres-Nápoles | 1 / 27 | 0.95 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 1 / 13 | 0.93 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 7 / 9 | 0.02 | 0.83 | 4-9 |
| 008 Reforma - General Prim | 3 / 16 | 0.80 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.75 | 0.01 | 1-8 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (32/34) a 117 (1/27)
2. Llevar **11 bicis** de 260 (20/20) a 012 (1/13)
3. Llevar **9 bicis** de 107-108 (52/56) a 113 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

991 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.111 | 0.035 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.239 | 0.058 |
| Persistencia 0/1 | 0.239 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
