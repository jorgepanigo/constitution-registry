# CoE Charter Registry

Registry de fragmentos de constitución para la extensión
[Charter](https://github.com/Fyloss/spec-kit-charter) de Spec Kit.

- `manifest.yml`: fragmentos obligatorios y recomendados.
- `fragments/`: un `.md` por tema (`global/`, `languages/`, ...).
- `sub-constitutions/`: reglas por paquete para monorepos (`packages_auth.md` → `packages/auth`).

Para modificar una regla, editá el fragmento, commiteá y pusheá. Los proyectos
la toman ejecutando `/speckit-charter-compose update`.
