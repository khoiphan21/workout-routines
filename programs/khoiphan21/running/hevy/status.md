# Hevy sync status — running

**Generated:** 2026-12-04T05:23:28.392Z

| Metric | Count |
|--------|------:|
| Program exercise slugs | 1 |
| Matched to Hevy | 1 |
| To create on Hevy | 0 |
| Map errors | 0 |

## Exercises to create

_None — all slugs matched or listed in `custom-exercises.json`._

| Repo title | Slug | File | Note |
|------------|------|------|------|


## Matched

| Repo title | Hevy title | Hevy ID | Score |
|------------|------------|---------|------:|
| Running | Running | AC1BB830 | 100% |

## Push

```bash
npm run hevy:fetch-exercises
npm run hevy:validate -- running
npm run hevy:list-duplicates -- --fetch
npm run hevy:push -- running --allow-create
```
