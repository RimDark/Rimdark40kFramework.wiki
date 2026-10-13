# Getting Started

## Depending on the framework

Add the framework as a mod dependency in your `About/About.xml`:

```xml
<modDependencies>
  <li>
    <packageId>Phonicmas.RimDark.FrameworkCore</packageId>
    <displayName>RimDark 40k - Framework</displayName>
  </li>
</modDependencies>
<loadAfter>
  <li>Phonicmas.RimDark.FrameworkCore</li>
</loadAfter>
```

Everything the framework defines lives in the `Core40k` C# namespace and is compiled into
`Core40k.dll`. Reference that assembly from your submod's `.csproj` the same way the framework's
own project references `Assembly-CSharp.dll` — a `<HintPath>` to the built
`Core40k.dll` under `Rimdark40kFramework/1.6/Assemblies/`, `<Private>False</Private>` (it must not
be copied into your own mod's `Assemblies` folder — RimWorld already loads it from the framework).

### 1.7 (Waylith engine)

RimWorld 1.7 runs on Ludeon's Waylith engine on .NET 10 instead of Unity/Mono. `UnityEngine.*`
types still exist (provided by the game's `UnityStubs.dll`) and remain the types Verse's API uses,
so mod code keeps using them. For a 1.7 project:

- Use an SDK-style project targeting `net10.0` (1.7's `Assembly-CSharp` references `System.Runtime`
  10.0, which a .NET Framework 4.8 project can't compile against).
- Reference `Assembly-CSharp.dll`, `UnityStubs.dll` and `Waylith*.dll` from the **game root** —
  `RimWorldWin64_Data/Managed` and the `UnityEngine.*Module.dll` files no longer exist.
- Reference Harmony from the Harmony mod's `1.7/Assemblies/0Harmony.dll` (Harmony 3).
- Reference `Core40k.dll` from `Rimdark40kFramework/1.7/Assemblies/`.

`Rimdark40kFramework/1.7/Source/Core40k/Core40k.csproj` is set up this way and can be used as a template. Assemblies built for
1.6 still load on 1.7 unchanged; Waylith redirects their Unity references at load time.

If your project references a library that was still built against Unity (for example VEF's 1.6
`VEF.dll`), the compiler reports `CS0012: The type 'Rect' is defined in an assembly that is not
referenced ... UnityEngine.CoreModule`, and VEF extension methods on `Rect` (such as `TakeTopPart`)
aren't found. Waylith fixes those references at load time, but the compiler can't. The framework
solves this with `1.7/Source/UnityFacades`: a compile-time-only project that builds stand-in
`UnityEngine.*Module` assemblies which type-forward every UnityEngine type to `UnityStubs.dll`
(`TypeForwarders.cs`, generated from the game's `UnityStubs.dll`). Add it to your own 1.7 project
with one reference per Unity module the library uses (VEF 1.6 uses these five):

```xml
<ItemGroup Condition="!Exists('$(WorkshopDir)2023507013\1.7\Assemblies\VEF.dll')">
  <ProjectReference Include="<path to>\Rimdark40kFramework\1.7\Source\UnityFacades\UnityFacades.csproj" Private="false" />
  <ProjectReference Include="<same path>" AdditionalProperties="FacadeName=UnityEngine.IMGUIModule" Private="false" />
  <ProjectReference Include="<same path>" AdditionalProperties="FacadeName=UnityEngine.TextRenderingModule" Private="false" />
  <ProjectReference Include="<same path>" AdditionalProperties="FacadeName=UnityEngine.PhysicsModule" Private="false" />
  <ProjectReference Include="<same path>" AdditionalProperties="FacadeName=UnityEngine.TilemapModule" Private="false" />
</ItemGroup>
```

The first reference builds `UnityEngine.CoreModule` (the default). Nothing from it is copied into
`Assemblies`, and the condition drops it automatically once VEF ships a 1.7 build. If a game
update removes a UnityEngine type, the facade fails to build on that `typeof` line. Remove the
line, or regenerate the list from the new `UnityStubs.dll`.

## Where to go next

- Adding coloring/decoration support to a new piece of apparel or a weapon:
  [Customization Framework](Customization-Framework) and [Decorations](Decorations).
- Giving a pawnkind a rank tree, or adding ranks other content can require:
  [Rank System](Rank-System).
- Giving a weapon swappable ammo/firing modes: [Changeable Ammo](Changeable-Ammo).
- Looking for a small utility extension (exclusive apparel, critical hits, weighted random
  gene/trait, etc.) before writing your own: [DefModExtension Reference](DefModExtension-Reference)
  and [Comps and Abilities](Comps-and-Abilities).
