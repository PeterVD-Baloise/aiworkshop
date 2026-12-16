# aiworkshop

AI Workshop - OpenEdge ABL Project (OpenEdge 12.8, sports2000 database).

Populated from the ProjectGengar `Step-16` branch.

## Contents

- `src/business/` - Business entity classes (`CustomerEntity.cls`, `EntityFactory.cls`) and dataset include (`CustomerDataset.i`)
- `src/` - GUI windows (`CustomerWin.w`, `ItemWin.w`)
- `dump/sports2000.df` - sports2000 database schema
- `doc/business-entity-pattern.md` - Business entity pattern documentation
- `.windsurf/` - Windsurf rules and workflows
- `.github/ISSUE_TEMPLATE/` - Issue templates

## Getting started

1. Set `DLC` to your OpenEdge 12.8 installation.
2. Create the sports2000 database with `ant db` (uses PCT, see `build.xml`).
3. Open the project in VS Code with the OpenEdge ABL extension (`openedge-project.json`).
