# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 17:17 (hora de Ciudad de México).

## Último pronóstico: 09/12 17:17 a 18:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 15 | 1.00 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.99 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 0 / 27 | 0.97 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 12 | 0.06 | 0.97 | 2-11 |
| 086 Sullivan-Insurgentes | 8 / 9 | 0.09 | 0.95 | 2-9 |
| 450 Ramos Arizpe- Av México Teno | 0 / 28 | 0.95 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.95 | 0.00 | 0-9 |
| 115 Roma-Dinamarca | 3 / 15 | 0.91 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 12 | 0.91 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 0 / 27 | 0.88 | 0.00 | 1-14 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 086 (8/9) a 115 (3/15)
2. Llevar **9 bicis** de 114 (20/21) a 008 (0/15)
3. Llevar **6 bicis** de 113 (12/12) a 020 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1629 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.211 | 0.082 |
| Persistencia 0/1 | 0.211 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
