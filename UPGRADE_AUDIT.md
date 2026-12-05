# Asset Upgrade & Publication Audit — `starman-roadster-exhibit`

- **Local Path:** `C:\github\poiesis\starman-roadster-exhibit`
- **Target GitHub Repository:** `https://github.com/qualia-poiesis/starman-roadster-exhibit` (**NOT ON GITHUB**)
- **Asset Family:** `cosmic_orbital_m0`
- **Assigned Execution Batch:** **Wave 7 — M0 Cosmic, Space-Weather & Orbital Manifolds**
- **Involves Human Beings (`selfhood.n3` / `agency.n3`):** `True`
- **Synth `0.0.41.22` `verify-outputs` Status:** `fail`
- **Active `webizen-website` References:** None wired yet

---

## 1. Current Container, Geometry & Binary State

| Deliverable / Check | Present / Value | Notes |
| :--- | :--- | :--- |
| **`.hmc` Container (`QBDL` v1)** | `1` file(s) | `starman-roadster-exhibit.hmc` (`8.09 MiB`, `18` entries, valid=`True`) |
| **Streaming LODs (`dist/lods/*.10d`)** | `3` file(s) | Target: `lod0`, `lod1`, `lod2` (+ `rhizosphere` for flora) |
| **Compiled `.q42` Vaults** | `artefact.q42, index.q42, starman-roadster-exhibit-gtop.q42` | Target: `index.q42` + `artefact.q42` |
| **Matter `.m64` / Field `.emf` / Audio `.qac`** | `m64=1`, `emf=1`, `qac=0` | Bidirectionally coupled physical & spectral sidecars |
| **VibeScript Recipe (`starman-roadster-exhibit.vibe`)** | `64` morphism calls (`22` distinct) | `actuation.vibe` present: `True` |
| **Git State** | `init=False`, `commits=0`, `dirty=0` | Remote: `UNSET` |

### Binary `.10d` Envelope Inspection

| `.10d` File | Header | Verts / Tris | Metric AABB (`min` -> `max` m) | Diag (m) | `HOLO` `0x0306` | `MSTR` `0x0304` | `CBLD` `0x0305` | `MAT4` / `UV01` / `SKL` |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `starman-roadster-exhibit-pbr.10d` | `v2` | `2472` / `4800` | `[-1.0, -0.01, -5.38]` -> `[1.0, 1.62, 2.06]` | `7.8747` | `True` | `True` | `True` | `MAT=True, UV=True, SKL=SKL2, EONT=True` |
| `starman-roadster-exhibit.10d` | `v2` | `2472` / `4800` | `[-1.0, -0.01, -5.38]` -> `[1.0, 1.62, 2.06]` | `7.8747` | `True` | `True` | `True` | `MAT=True, UV=True, SKL=SKL2, EONT=True` |

---

## 2. Ontological, SHACL/N3 & W3C Solid Alignment Status

- **`manifest.q42.yaml` (`yaml-ld-q42` v2):** `True` | **`L0`–`L6` Strata:** `True` (`L6_QuantumPhysics`: `True`)
- **10D Coordinates:** `False` | **3 Delivery Profiles (`film`/`open_world_game`/`cartoon`):** `False` | **Component/Organ BOM:** `False`
- **N3Logic (`.n3`) Files:** `2` | **SHACL (`shapes.shacl.ttl`) Files:** `0` | **ShEx (`.shex`) Files:** `0` | **Legacy OWL Axioms Present:** `False`
- **QUDT Physical Units:** `False` | **Human-Being Grounding (`selfhood.n3` / `agency.n3`):** `False` | **W3C Solid Exit Metadata:** `False`
- **Google Colab High-RAM Ontology Burst Candidate (`synth colab`):** `True` *(strictly native QualiaDB/Synth runtime, `disallow_third_party_rdf_engines: true`)*

### Recommended External Ontology Bindings (`C:\github\lod-cloud\lod-q42-ontology-index.jsonld`)
- **`bioportal-aero`** (*Adverse Event Reporting ontology*, tier `T3_BioPortalApiReady`, migrate OWL -> SHACL+N3)
- **`artxscienceinternational-wikidata`** (*Wikidata entry for Art × Science International*, tier `T1_DirectQ42Ready`, direct RDF/N3/SHACL)
- **`dbpedia`** (*DBpedia*, tier `T1_DirectQ42Ready`, migrate OWL -> SHACL+N3, **Colab High-RAM Burst**)

---

## 2B. Semantic Spatial, Horizon & Boundary Description (`GTOP` `0x0300` + `RCC8` `.q42` + `.m64`)

- **Current `GTOP` (`0x0300` Geometry-Topology Complex) in `.10d`:** `False` | **Primary Terrain/Hydrology Substrate:** `False`
- **Role in Spatial Scripting:** Cosmic / Orbital Reference Frame, Field-Boundary & Line-of-Sight Descriptor — couples `M0` orbital mechanics and space-weather envelopes to `M1` planetary/catchment coordinates.

### Required Structured Boundary, Horizon & Socket Contracts
- **Reference Frame & Ephemeris Domain Boundary:** ICRF / ITRS / Geocentric-Solar-Magnetospheric (`GSM`) frame transform, orbital altitude shell (`LEO`/`MEO`/`GEO`/`Heliocentric`), and gravitational sphere of influence.
- **Electromagnetic & Plasma Boundary Surfaces (`HOLO` `0x0306` + `.emf`):** bow-shock / magnetopause standoff surface, radiation-belt keep-out shells, solar-irradiance umbra/penumbra cones, and RF downlink footprint polygon on Earth terrain.
- **Docking, Gimbal & Thruster Plume Envelopes (`GTOP` 0-cells + `audit_assembly_clearance`):** solar-wing sweep clearance, antenna field-of-regard cone, docking port ring, and thruster plume impingement keep-out cone.

---

## 2C. Responsive `.q42` Environmental Logic, Online Botany Datasets, Variants & Foliage Architecture

- **Responsive Interaction Vault (`SLG-VM` `N3Logic` inside `.hmc`):** `dist/artefact.q42` (currently has `N3Logic` rules: `False`)
- **Multi-Variant `TwinFamilyManifest` (`variant_matrix.rs`) Present:** `False` | **`PROC` (`SectionType=18`) Procedural Seed Section:** `True`
- **Variant & Seeded Diversity Target:** Optional operational state / configuration variants via `IOVR` (`0x0302`) instance overrides (`new`, `weathered`, `deployed`, `stowed`).

### Declarative Cross-Entity & Responsive Environment Rules (`.q42` + `actuation.vibe`)
- **Responsive Human-Environment & Microgrid/Water Coupling (`N3Logic` in `artefact.q42`):** React declaratively to natural-person proximity/occupancy (threshold lighting, accessible door assist, acoustic damping), weather/environmental fields (rainwater roof-harvest flow into tank `.q42`, solar `.emf` irradiance -> battery SOC, high-wind awning/rotor safehold), and terrain contact (vehicle tire rutting/grass depression).

---

## 3. Rigging, Animation, Runtime Scripting, Triggers/Macros & Tiny-LLM (`p64`) Readiness

- **Current `.10d` Binary Sections:** `SKL1/SKL2=True` | `EONT (SectionType 17 Affordance Table)=True` | `MRP1 Morphs=False`
- **Current `source/actuation.vibe` State:** `stub_only` (`939 B`, canonical `on_tick`/`on_trigger`/`on_macro` hooks=`False`)
- **Required Rigging & Articulation:** Orbital / celestial Hamiltonian & gimbal rig (`HOLO` `0x0306` stationary-action $\delta S=0$ + `compile_skl2_rig`): `barycentric_orbit_frame`, `body_spin_axis`, 2-DOF `solar_array_wing_gimbal` (sun-tracking), `high_gain_antenna_gimbal` (ground-station tracking), and `MRP1`/`HOLO` magnetopause / coronal-loop compression.
- **Required Animation Clips / Blendspaces (`ABSM` / `NLA`):** `keplerian_orbit_and_axial_spin`, `solar_wing_deploy_and_sun_track`, `comms_dish_target_slew`, `cme_solar_wind_magnetosphere_compression`

### Required Event Triggers (`IntentBus` / `DirectSpaceState` / Environmental)
- `trigger.solar_flare_cme_arrival (`space_weather` Kp/Bz surge -> compress magnetopause `HOLO` field & trigger satellite safe-mode)`
- `trigger.eclipse_umbra_entry (sun occlusion raycast -> switch bus to battery discharge &feather thermal radiators)`
- `trigger.ground_station_pass_window (line-of-sight elevation > 10 deg -> slew high-gain dish & downlink telemetry)`

### Required Multi-Step Composable Macros (SHACL-Gated)
- `macro.space_weather_storm_safehold: stow/feather sensitive arrays -> orient shield axis -> log `.q42` telemetry event`
- `macro.acquire_and_downlink_pass: slew antenna IK to Cotter/community mast -> verify link margin -> stream `.q42` packet`

### Future Tiny-LLM (`.p64`) Preparation Contract *(Interface Prep Only — Model Weights Separate)*
- **EONT & AI Tool Projection:** Invoke `qualia.twin.evaluate_ethogram_and_entity_affordance` with `export_ai_tools: true` so every `AffordanceBinaryRecord` (`action_id`, preconditions, state deltas, `animation_clip_id`) exports a deterministic tool/macro descriptor.
- **Governed Token Decoding (`infer.decode.governed_token_step`):** Pin stable 64-bit `action_id` & `macro_id` symbols in `ontology/*.n3` so a future tiny `.p64` model (`infer.decode.governed_token_step`) selects only valid, grammar-constrained action/macro IDs — never raw joint floats.
- **Compact Observation Slot Summary:** Expose `summarize_observation(instance_state_64)` in `source/actuation.vibe` emitting <= 16 named semantic slots (< 128 tokens) for tiny-LLM context windows.
- **Closed-World SHACL + Deontic Firewall:** Gate every LLM-proposed trigger/macro through `shacl_credential_gate` + `deontic_govern` (`qualia-agency.shacl.ttl`) before `QualiaPortal` executes any `SKL2` motor or port mutation.

---

## 4. Required Updates Before Initial Release (`12` Items)

1. [ ] **[Structured Semantic Spatial & Boundary Description (`GTOP` `0x0300` + `RCC8` `.q42`)]** Seal anchored `GTOP` geometry-topology graph (`qualia.topology.harbour_gtop_geometry_graphs`, currently `GTOP=False`) + `RCC8`/situated spatial predicates (`qualia.q42.encode_spatial_predicates_and_situated_place_time`) encoding footprints, horizon/enclosure boundaries, clearance zones, NavMesh portals, and 3D socket anchors for deterministic VibeScript/SHACL scripting.
2. [ ] **[Responsive Environmental & Cross-Entity Logic (`dist/artefact.q42` inside `.hmc`)]** Author zero-heap `N3Logic` (`SLG-VM`) interaction rules in `ontology/` -> `dist/artefact.q42` coupling `GTOP`/`RCC8` contact, `EONT` affordances, and `actuation.vibe` (e.g., walk-through grass parting, herbivore grazing morph + physiological regrowth, perching/browsing, weather/soil/microgrid feedback).
3. [ ] **[Runtime Scripting & Macros (`source/actuation.vibe`)]** Upgrade `actuation.vibe` (currently `stub_only`, `939 B`) to implement `on_spawn`, `on_tick`, `on_trigger`, `on_macro`, and `summarize_observation` driving `SKL2` clips `['keplerian_orbit_and_axial_spin', 'solar_wing_deploy_and_sun_track', 'comms_dish_target_slew']`.
4. [ ] **[Tiny-LLM (`.p64`) Readiness Contract]** Project `export_ai_tools: true` (`qualia.twin.evaluate_ethogram_and_entity_affordance`) + grammar-constrained `action_id`/`macro_id` lexicon and SHACL/deontic firewall hooks so a future tiny `.p64` model can safely trigger macros without re-authoring the asset.
5. [ ] **[10D Coordinates]** Add `coordinates_10d: [q, v, w, x, y, z, t, alpha, mu, sigma]` in `manifest.q42.yaml`.
6. [ ] **[Three Delivery Profiles (`FILM` / `GAME` / `TOON`)]** Declare distinct `film`, `open_world_game`, and `cartoon` delivery profiles in `manifest.q42.yaml` (`ID-04`).
7. [ ] **[Hierarchical Component/Organ BOM]** Populate `components:` (for `poiesis`) or `organs:`/`anatomical_parts:` (for `intenteco`) with distinct part DIDs (`REQ-MADE-001`).
8. [ ] **[Epistemic Zone & Commons Policy Fix]** Change `epistemic_zone: "fiction"` / `fiction: true` to `epistemic_zone: "reality"` (`fiction: false`) and declare `licence_policy: "PermissiveCommons"`.
9. [ ] **[Author SHACL Shapes (`shapes.shacl.ttl`)]** Add closed-world SHACL validation shapes (`ontology/shapes.shacl.ttl`) enforcing QUDT bounds, BOM/organ completeness, and deontic constraints.
10. [ ] **[QUDT Physical Quantities]** Annotate mass, dimensions, density, modulus, power, and flow rates with `http://qudt.org/schema/qudt/` units.
11. [ ] **[Human-Being Ontology Grounding (`involvesHumanBeings: true`)]** Bind operator/occupant/steward affordances and safety/ergonomic clearances to `qualiaDB/core-ontologies/selfhood.n3`, `agency.n3`, and `qualia-agency.shacl.ttl`.
12. [ ] **[Git Init & Clean v1 Release]** Initialize Git repository (`main` branch), add `.gitignore`, set `origin` to `https://github.com/qualia-poiesis/starman-roadster-exhibit.git`, and push single clean post-upgrade commit.

## 5. Desirable / High-Grade Enhancements (`2` Items)

1. [ ] **[W3C Solid Exit Strategy Metadata]** Add W3C Solid Pod export mappings (`solid:TypeIndex`, `acp:AccessControl`, lossless `.q42` <-> `.ttl`/`.nq` roundtrip provenance) aligned with `lod-cloud/solid_exit_exporter.py`.
2. [ ] **[193-Row Deliverable Dossier (`dossier/claims.json`)]** Populate/refresh pinned catalogue `2026-10-24.2` deliverable ledger (`model-completion-claims.md`).

---

## 6. Morphisms Currently Invoked in Source `.vibe`

`hypermedia.electromagnetics.compile_emf`, `hypermedia.electromagnetics.render_spectral_slice`, `hypermedia.geodesy.compile_m64`, `hypermedia.kinetics.bind_skin_and_morphs`, `hypermedia.kinetics.compile_skl2_rig`, `hypermedia.kinetics.evaluate_nla_channelbag`, `hypermedia.kinetics.interpolate_motor_fti`, `hypermedia.kinetics.solve_two_bone_ik`, `hypermedia.kinetics.step_cartoon_kinetics`, `hypermedia.kinetics.step_island_xpbd`, `hypermedia.manifold.compile_10d_pbr`, `hypermedia.manifold.loft`, `hypermedia.manifold.simplify`, `hypermedia.manifold.sweep_assembly_profile`, `hypermedia.radiance.encode_rgba_png`, `hypermedia.surface.compile_bsdf_graph`, `hypermedia.surface.compute_mikktspace`, `hypermedia.surface.pack_pbr_set`, `hypermedia.surface.synthesize_maps`, `hypermedia.surface.unwrap_slim`, `qualia.manifold.compile_ssm1_and_eont_affordances`, `qualia.topology.harbour_gtop_geometry_graphs`
