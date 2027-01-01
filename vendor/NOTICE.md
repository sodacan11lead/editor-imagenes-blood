BloodHeroUI v0.1.2 (https://github.com/Porabuild/BloodHeroUI, Apache-2.0,
ver LICENSE-BloodHeroUI) vendorizado en core/, theme/ y components/ sin los
archivos de test. Único cambio de código: en components/paint.blood la
función font() redirige los slots sans del sistema (0,1,2,3,5) a slots de
usuario (16..20) para poder registrar Inter, porque pkg/ui rechaza
re-registrar slots < 16. También se quitó test_deps hero.scene de
components/package.blood.

Parches para Blood 0.0.24 (2026-12-26), porque BloodHeroUI v0.1.2 usa
APIs que 0.0.24 eliminó y `blood rewrite` no toca paquetes locales:
- ui.motion.* -> motion.* (nuevo paquete pkg/motion) en todo el vendor,
  y dependencia "motion" añadida en components/package.blood.
- components/paint.blood: eliminada theme_spec() (ui.tokens.ThemeSpec ya
  no existe y nada la usaba) y su helper rgb().
- components/overlays/popover.blood: Popover.resolve reescrito en f32
  propio (flip/shift con margen 8 y clamp al viewport) sin ui.Placement,
  ui.PtRect ni ui.resolve_anchor, eliminados en 0.0.24. API pública igual.

Parches para Blood 0.0.26 (2026-12-28):
- components/forms/textarea.blood: ui.FieldSelection -> ui.doc.Selection
  (aplicado con `blood rewrite --to 0.0.26 --from 0.0.25 --apply`).
- Msg: std.Storable añadido donde ui.View lo exige en 0.0.26:
  calendar_page (dates/calendar.blood), checkbox_group (forms/choice.blood),
  input y search_field (forms/field.blood), number_field
  (forms/number.blood), collection_view y list_box (forms/list_box.blood,
  este además std.Clone) y table (display/table.blood, std.Clone +
  std.Storable).
- En el editor (fuera del vendor): Dep ui.tokens declarada en
  package.blood, porque 0.0.26 rechaza referencias a paquetes no
  declarados; y package.lock repineado a refs/tags/v0.0.26.

Blood 0.0.27, 0.0.28 y 0.0.29 (2026-12-30/31): sin parches nuevos.
`blood rewrite` por pasos no modificó ningún archivo del editor ni del
vendor, y `blood check`, `blood lint` (0 hallazgos) y `blood test`
(6/6) pasan con el vendor tal cual estaba parcheado para 0.0.26.
