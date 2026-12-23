# Changes compared to the original

Based on [TWIX99b/ha-vorwerk-kobold](https://github.com/TWIX99b/ha-vorwerk-kobold) 0.8.0.

## 0.8.0.1

- The cleaned area sensor has a new attribute `rooms` with id, name, state and
  area of each room in the current or last run.
- The last cleaning image and the last run sensor also request room (zone)
  runs, not only whole-map runs. If the cloud rejects this, the original
  request is used.
- Name, links and version changed to tell this version apart from the original.
