# Vehicles

Support for [Vehicle Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=3014915404)
vehicles (1.7). Vehicle Framework stays optional for the framework itself: everything here is
looked up by name and does nothing when it is not loaded (see [Compatibility](Compatibility)). A
content mod that adds vehicles lists Vehicle Framework as its own dependency.

## Crew efficiency — `DefModExtension_VehicleCrewEfficiency`

Vehicle Framework decides whether a turret may fire from its roles' `slotsToOperate`: the turret
either has enough crew or it is disabled. This extension adds the in-between. Set `slotsToOperate`
lower than `slots` (or to `0`) so the turret works short-handed, then use the curves to make it
worse the fewer crew it has.

```xml
<Vehicles.VehicleTurretDef ParentName="VehicleTurretBase">
  <defName>BEWH_Land_Raider_MainTurret</defName>
  ...
  <modExtensions>
    <li Class="Core40k.DefModExtension_VehicleCrewEfficiency">
      <crewScope>Turret</crewScope> <!-- Turret (default) or Vehicle -->
      <rotationSpeedFactorByCrew>
        <points>
          <li>(0, 0.5)</li>  <!-- nobody: half rotation speed -->
          <li>(1, 0.75)</li>
          <li>(2, 1)</li>    <!-- full crew: unchanged -->
        </points>
      </rotationSpeedFactorByCrew>
      <maxRangeFactorByCrew>
        <points>
          <li>(0, 0.5)</li>
          <li>(2, 1)</li>
        </points>
      </maxRangeFactorByCrew>
      <warmupFactorByCrew>
        <points>
          <li>(0, 2.5)</li>  <!-- nobody: 2.5x the warm-up -->
          <li>(1, 1)</li>
        </points>
      </warmupFactorByCrew>
    </li>
  </modExtensions>
</Vehicles.VehicleTurretDef>
```

| Field | Default | Meaning |
|---|---|---|
| `crewScope` | `Turret` | What the curves' X value counts. `Turret`: pawns seated in a role whose `turretIds` lists this turret's `key` or `groupKey`. `Vehicle`: every pawn seated in any role with the `Turret` handling type, whichever turret it is for. |
| `rotationSpeedFactorByCrew` | none | Multiplier on the turret def's `rotationSpeed`. |
| `maxRangeFactorByCrew` | none | Multiplier on the turret's max range. Turrets without a range limit (`maxRange` 0 or less) are left alone. |
| `warmupFactorByCrew` | none | Multiplier on the turret's warm-up time. Above 1 is slower. |

- Each curve is a normal `SimpleCurve`: X is the crew count, Y the multiplier, values in between
  are interpolated and values past either end use the nearest point. A curve left out changes
  nothing. Results below 0 are treated as 0.
- Put it on a `Vehicles.VehicleTurretDef`, or on a `Vehicles.VehicleDef` to apply to every turret
  of that vehicle. A turret's own extension wins over its vehicle's.
- It only changes how well a turret works. Whether it may fire at all is still `slotsToOperate`.
- Crew are counted as pawns sitting in the role, whether or not they are capable of operating it.
- The crew count is re-read every 30 ticks, so a change shows within half a second of a pawn
  boarding or leaving.

### How it is applied

`VehicleFrameworkCompat.Apply(harmony)`, from `Core40kMod`'s constructor:

- `VehicleTurret.MaxRange` and `VehicleTurret.WarmupTicks` get a **postfix** that multiplies the
  value Vehicle Framework returned, so its own calculation always runs.
- `VehicleTurret.TurretRotationTick` gets a **transpiler** that scales every read of
  `VehicleTurretDef.rotationSpeed` in that method, wherever it is.

If Vehicle Framework renames one of these, that one effect is skipped with a warning in the log
and the rest keep working.

## Explosion-spawned things — `DefModExtension_InheritInstigatorFaction`

Not vehicle-specific, but written for mine-laying rockets. See
[DefModExtension Reference](DefModExtension-Reference#defmodextension_inheritinstigatorfaction).
