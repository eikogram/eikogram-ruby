# Changelog

## Unreleased

- Depend on `eikogram-ps` (renamed from `eikogram-postscript`) and validate
  PostScript through `Eikogram::Ps.validate`.

## 0.1.3

- `eikogram validate` runs SVG through the embedded eikogram-svg conformance
  lens (`Eikogram::Svg.validate`); the standalone `eikogram-svg-conform`
  dependency is dropped.
- The PDF named profiles, CGM (WebCGM 2.1) and EMF run through the embedded
  conformance lenses of their family gems (`Eikogram::Pdf.validate`,
  `Eikogram::Cgm.validate`, `Eikogram::Emf.validate`).
- Diagnostic codes follow the lenses' requirement ids: PDF profile violations
  gain the `pdf.` prefix (e.g. `pdf.6.1-2`) and CGM WebCGM findings the
  `webcgm.` prefix (e.g. `webcgm.missing_profile_id`).

## 0.1.2

- The Drawing Model classes compare by value: `==`, `eql?` and `hash`
  follow the wrapped `eikogram` value's `PartialEq`.
- Bind `eikogram` 0.1.2 (default-feature vocabulary unchanged from 0.1.1;
  the crate's optional `gradients` and `raster` features stay off).
- Build the native extension on magnus 0.9.5 (the Ruby 4.1 Windows `rb_len_t` build fix).

## 0.1.0

- Initial release: the `eikogram` umbrella gem and command.
- `eikogram validate FILE... [--profile NAME] [--level NAME] [--json]`
  detects SVG, PDF, CGM, EMF and PostScript/EPS from content and runs the
  matching family-gem validator.
- `eikogram formats`, `eikogram profiles`, `eikogram --version`.
- Exit codes: 0 conformant, 1 nonconformant, 2 error.
