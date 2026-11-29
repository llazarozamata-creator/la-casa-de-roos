# Calendarios de ensayo para la prueba integral GHL (Tarea 109)

Archivos `.ics` sintéticos, sin datos reales, para configurar temporalmente
las variables `AIRBNB_ICAL_ROOS_*` **solo en el entorno Preview** del proyecto
de prueba `roos-pruebas-108`. No tocan Production ni ningún calendario real
de Airbnb. Esta rama (`test/ical-fixtures-ghl-preview`) no forma parte del PR
de la aplicación; existe únicamente para alojar estos archivos como URLs
`raw.githubusercontent.com` públicas y estáticas.

Fechas fijas (no relativas a "hoy"), separadas por mes para que los
escenarios no se mezclen entre sí.

| Habitación | Archivo | Bloqueo | Fuera del bloqueo |
|---|---|---|---|
| roos-corazon | corazon.ics | 2027-04-20 → 2027-04-25 | libre todo el resto del año |
| roos-centro | centro.ics | 2027-04-01 → 2027-04-06 | libre todo el resto del año |
| roos-familiar | familiar.ics | 2027-02-10 → 2027-02-13 | libre todo el resto del año |
| roos-mini-centro | mini-centro.ics | 2027-03-05 → 2027-03-07 | libre todo el resto del año |
| roos-vista | (sin archivo) | — | la variable debe apuntar a una ruta **inexistente** del repo (404 real), para simular un error de calendario |

## Escenarios y fechas de prueba

1. **Cinco habitaciones sin bloqueos**: `checkin=2027-01-10&checkout=2027-01-13`.
   Ninguna de las cuatro habitaciones con archivo tiene eventos en enero;
   `roos-vista` queda fuera de combinación (no_verificable) porque su enlace
   siempre falla — para esta demostración usar `preferencias` no es necesario,
   pero ten presente que `roos-vista` nunca aparecerá como "sin_bloqueos"
   mientras su enlace sea el roto (ver punto 5).
2. **Familiar ocupada, otras libres**: `checkin=2027-02-10&checkout=2027-02-13`.
3. **Una habitación parcialmente ocupada durante la estancia**:
   `checkin=2027-03-04&checkout=2027-03-08` (4 noches; el bloqueo de
   mini-centro cubre 2 de esas 4 noches → `estado: "bloqueada"`,
   `nochesBloqueadas: 2`).
4. **Dos habitaciones con disponibilidad en fechas que no coinciden**:
   llamar dos veces con fechas distintas.
   - `checkin=2027-04-01&checkout=2027-04-06`: `roos-centro` bloqueada,
     `roos-corazon` libre.
   - `checkin=2027-04-20&checkout=2027-04-25`: `roos-corazon` bloqueada,
     `roos-centro` libre.
   Ninguna ventana deja a ambas libres al mismo tiempo.
5. **Error de calendario**: cualquier fecha futura válida con `roos-vista`
   incluida (por defecto, todas las llamadas la incluyen) — su enlace
   apunta a una ruta que no existe en el repositorio, así que Airbnb
   (en este caso GitHub) responde 404 real y la unidad queda
   `no_verificable`. El caso de **timeout** (enlace que no responde en
   12 s) no se reproduce aquí mismo porque exige un servidor controlable;
   ya está cubierto por las pruebas automatizadas
   (`group-availability.e2e.test.ts`, caso "calendario que no responde").
6. **Cinco huéspedes que requieren tres habitaciones**: reutilizar la
   ventana libre de enero (`checkin=2027-01-10&checkout=2027-01-13`) con
   `adultos=5`.
7. **Fechas inválidas / ausencia de combinaciones**: no depende de ningún
   calendario.
   - Inválida: `checkin=2027-01-13&checkout=2027-01-10&adultos=2` → 400.
   - Sin combinación por capacidad: `checkin=2027-01-10&checkout=2027-01-13&adultos=12`
     → `combinaciones: []`, `sinCombinacionMotivo: "excede_capacidad_total_de_las_cinco_unidades"`.

## Reversión

Esta rama y estos archivos son desechables: una vez validada la integración,
se puede eliminar la rama (`git push origin --delete test/ical-fixtures-ghl-preview`)
y quitar las variables `AIRBNB_ICAL_ROOS_*` del entorno Preview de
`roos-pruebas-108`. No afecta a Production ni al repositorio original
`GeLX7/la-casa-de-roos`.
