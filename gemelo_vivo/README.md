# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 09:52 (hora de Ciudad de México).

## Último pronóstico: 23/12 09:52 a 10:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.2 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 0 / 21 | 0.98 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.93 | 13-15 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.89 | 8-11 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.84 | 27-30 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.71 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 2 / 21 | 0.60 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.58 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.55 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 12 / 15 | 0.00 | 0.47 | 10-15 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (14/15) a 086 (0/17)
2. Llevar **12 bicis** de 117 (29/30) a 260 (0/21)
3. Llevar **7 bicis** de 048 (10/11) a 270 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2584 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.186 | 0.107 |
| Persistencia | 0.182 | 0.095 |
| Persistencia 0/1 | 0.182 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
