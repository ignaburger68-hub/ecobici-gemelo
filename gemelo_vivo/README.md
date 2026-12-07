# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 10:47 (hora de Ciudad de México).

## Último pronóstico: 07/12 10:46 a 11:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 13-17 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.97 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 0 / 30 | 0.94 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 31 / 32 | 0.00 | 0.91 | 27-32 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.86 | 10-13 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.80 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.78 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.73 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 20 / 22 | 0.00 | 0.68 | 18-22 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.67 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 031 (31/32) a 086 (0/17)
2. Llevar **8 bicis** de 113 (12/13) a 256 (1/20)
3. Llevar **9 bicis** de 008 (17/17) a 041 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1458 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.217 | 0.095 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
