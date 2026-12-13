# Race Track & Street Props Low Poly 3D: 166 breakable low poly 3D models of race track, roadside and street props (glTF/GLB, CC0)

🇬🇧 **English** · 🇧🇷 [Português](README.pt-BR.md) · 🇪🇸 [Español](README.es.md)

![Mosaic of the 166 low poly props: cones, hay bales, tires, chevron signs, fences, crates, pallets, saplings, rocks, a jump ramp, a podium, tools, chairs, shop furniture, benches, lamp posts, hydrants, a popcorn cart and an ox cart](docs/all-props.jpg)

https://github.com/user-attachments/assets/b5d738ac-eb3c-40ea-8ed1-9341df787d7e

▶️ **[Watch the video on YouTube](https://www.youtube.com/watch?v=5mKvgGSDqMs)** · ⬇️ **[Download the zip from the pack page](https://kkyqr.itch.io/race-track-street-props-low-poly-3d)** (free, optional donation)

**Race Track & Street Props Low Poly 3D** is a free pack of 166 low poly 3D models of scenery props for racing and driving games, with the retro look of 64-bit consoles: rally stage and race track roadside, start and finish, team service park, car dealership, town street and country village. Each prop is a binary glTF 2.0 file (`.glb`) of 6.0 to 144.7 KB, with 20 to 1,408 triangles (234 on average), vertex colors and one small 64×64 px texture per material, with bilinear filtering. **85 of them break**: the same file holds the whole object and the pre-fractured pieces, and the catalog gives the mass, impact resistance, collider and pieces of each one, so your game's physics can knock over, throw and break the objects. 156 props come from a rally game in development and 10 were made just for this pack; everything is generic, with no real company brand, logo or text.

## At a glance

| | |
|---|---|
| Props | 166: racing and roadside (95) · service park (26) · car dealership (17) · town and village (28) |
| Format | binary glTF 2.0 (`.glb`), one prop per file, textures embedded (also as PNG in `textures/`) |
| Triangles per prop | 20 to 1,408 (average 234) |
| File size | 6.0 to 144.7 KB |
| Breakable | 85, with 2 to 7 pre-fractured pieces |
| Masses | 1 to 1,200 kg |
| Materials | metal 51, wood 34, plastic 25, foliage 14, fabric 12, rubber 7, concrete 7, stone 5, straw 4, glass 4, cardboard 3 |
| Textures | one per material, 64×64 px, in grayscale (the color comes from the vertex color) |
| Scale and axes | meters, Y up, front toward +Z, origin on the ground, at the center |
| Objects | `Whole` (the assembled prop) and, on breakable props, `Piece_00`, `Piece_01`... |
| Catalog | [`catalog.json`](catalog.json): name, section, description, mass, collider, resistance and pieces of every prop, in English and Portuguese |
| Author | Kayque Rotondo |
| License | public domain, [CC0 1.0](LICENSE) |

## Racing and roadside

Cones, hay bales, tires, marker posts, chevron and warning signs, kilometer markers, fences, hedges, steel guard rails, roadworks and level crossing signs, telegraph poles, barriers, drums, boxes, pallets, saplings, bushes, ferns, tumbleweeds, logs and rocks: what sits at the side of a rally stage or race track and can be run over. And what sets up the start and the finish: a jump ramp, a podium, an inflatable arch, a timing table, a windsock and a PA speaker. 95 props.

![Racing and roadside: 95 props](docs/racing-and-roadside.jpg)

| Preview | Prop | Material | Mass | Breaks | Flies | Triangles | Used in |
|---|---|---|---|---|---|---|---|
| <img src="previews/traffic_cone.jpg" width="96" alt="Traffic cone, low poly plastic prop"> | **Traffic cone**<br>[`traffic_cone.glb`](models/traffic_cone.glb) | plastic | 3.0 kg | no | yes | 184 | racing, service park, town |
| <img src="previews/traffic_cone_small.jpg" width="96" alt="Small cone, low poly plastic prop"> | **Small cone**<br>[`traffic_cone_small.glb`](models/traffic_cone_small.glb) | plastic | 1.2 kg | no | yes | 108 | racing, service park |
| <img src="previews/tubular_delineator.jpg" width="96" alt="Tubular delineator, low poly plastic prop"> | **Tubular delineator**<br>[`tubular_delineator.glb`](models/tubular_delineator.glb) | plastic | 4.0 kg | no | yes | 136 | racing, town |
| <img src="previews/hay_bale_small.jpg" width="96" alt="Small hay bale, low poly straw prop"> | **Small hay bale**<br>[`hay_bale_small.glb`](models/hay_bale_small.glb) | straw | 22 kg | yes, 3 pieces (110 N·s) | yes | 68 | racing, service park |
| <img src="previews/hay_bale_large.jpg" width="96" alt="Large hay bale, low poly straw prop"> | **Large hay bale**<br>[`hay_bale_large.glb`](models/hay_bale_large.glb) | straw | 380 kg | yes, 4 pieces (1,900 N·s) | no | 80 | racing |
| <img src="previews/round_hay_bale.jpg" width="96" alt="Hay roll, low poly straw prop"> | **Hay roll**<br>[`round_hay_bale.glb`](models/round_hay_bale.glb) | straw | 300 kg | yes, 4 pieces (1,800 N·s) | no | 96 | racing |
| <img src="previews/hay_bale_stack.jpg" width="96" alt="Stack of bales, low poly straw prop"> | **Stack of bales**<br>[`hay_bale_stack.glb`](models/hay_bale_stack.glb) | straw | 66 kg | yes, 3 pieces (165 N·s) | no | 204 | racing, service park |
| <img src="previews/tire_stack_3.jpg" width="96" alt="Stack of 3 tires, low poly rubber prop"> | **Stack of 3 tires**<br>[`tire_stack_3.glb`](models/tire_stack_3.glb) | rubber | 27 kg | yes, 3 pieces (81 N·s) | yes | 432 | racing, service park |
| <img src="previews/tire_stack_5_painted.jpg" width="96" alt="Stack of 5 painted tires, low poly rubber prop"> | **Stack of 5 painted tires**<br>[`tire_stack_5_painted.glb`](models/tire_stack_5_painted.glb) | rubber | 45 kg | yes, 5 pieces (135 N·s) | no | 720 | racing |
| <img src="previews/old_tire.jpg" width="96" alt="Old tire, low poly rubber prop"> | **Old tire**<br>[`old_tire.glb`](models/old_tire.glb) | rubber | 9.0 kg | no | yes | 144 | racing, service park, town |
| <img src="previews/tire_barrier.jpg" width="96" alt="Tire barrier, low poly rubber prop"> | **Tire barrier**<br>[`tire_barrier.glb`](models/tire_barrier.glb) | rubber | 70 kg | yes, 7 pieces (245 N·s) | no | 876 | racing |
| <img src="previews/marker_post_wood.jpg" width="96" alt="Wooden marker post, low poly wood prop"> | **Wooden marker post**<br>[`marker_post_wood.glb`](models/marker_post_wood.glb) | wood | 6.0 kg | yes, 3 pieces (21 N·s) | yes | 76 | racing |
| <img src="previews/marker_post_painted.jpg" width="96" alt="Painted marker post, low poly wood prop"> | **Painted marker post**<br>[`marker_post_painted.glb`](models/marker_post_painted.glb) | wood | 6.0 kg | yes, 2 pieces (21 N·s) | yes | 68 | racing, town |
| <img src="previews/snow_stake.jpg" width="96" alt="Snow stake, low poly plastic prop"> | **Snow stake**<br>[`snow_stake.glb`](models/snow_stake.glb) | plastic | 2.0 kg | yes, 2 pieces (12 N·s) | yes | 72 | racing |
| <img src="previews/marker_post_red.jpg" width="96" alt="Red marker post, low poly wood prop"> | **Red marker post**<br>[`marker_post_red.glb`](models/marker_post_red.glb) | wood | 4.0 kg | yes, 2 pieces (14 N·s) | yes | 44 | racing |
| <img src="previews/marker_post_white.jpg" width="96" alt="White marker post, low poly wood prop"> | **White marker post**<br>[`marker_post_white.glb`](models/marker_post_white.glb) | wood | 4.0 kg | yes, 2 pieces (14 N·s) | yes | 44 | racing |
| <img src="previews/chevron_sign_left.jpg" width="96" alt="Left-turn chevron sign, low poly wood prop"> | **Left-turn chevron sign**<br>[`chevron_sign_left.glb`](models/chevron_sign_left.glb) | wood | 18 kg | yes, 4 pieces (54 N·s) | yes | 216 | racing |
| <img src="previews/chevron_sign_right.jpg" width="96" alt="Right-turn chevron sign, low poly wood prop"> | **Right-turn chevron sign**<br>[`chevron_sign_right.glb`](models/chevron_sign_right.glb) | wood | 18 kg | yes, 4 pieces (54 N·s) | yes | 216 | racing |
| <img src="previews/chevron_sign_wide.jpg" width="96" alt="Wide chevron sign, low poly wood prop"> | **Wide chevron sign**<br>[`chevron_sign_wide.glb`](models/chevron_sign_wide.glb) | wood | 32 kg | yes, 5 pieces (96 N·s) | yes | 280 | racing |
| <img src="previews/kilometer_marker.jpg" width="96" alt="Kilometer marker, low poly concrete prop"> | **Kilometer marker**<br>[`kilometer_marker.glb`](models/kilometer_marker.glb) | concrete | 90 kg | no | no | 108 | racing, town |
| <img src="previews/kilometer_marker_wood.jpg" width="96" alt="Wooden marker, low poly wood prop"> | **Wooden marker**<br>[`kilometer_marker_wood.glb`](models/kilometer_marker_wood.glb) | wood | 12 kg | yes, 2 pieces (42 N·s) | yes | 100 | racing |
| <img src="previews/warning_sign.jpg" width="96" alt="Warning sign, low poly metal prop"> | **Warning sign**<br>[`warning_sign.glb`](models/warning_sign.glb) | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 64 | racing, town |
| <img src="previews/jump_warning_sign.jpg" width="96" alt="Jump sign, low poly metal prop"> | **Jump sign**<br>[`jump_warning_sign.glb`](models/jump_warning_sign.glb) | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 56 | racing |
| <img src="previews/dangerous_curve_sign.jpg" width="96" alt="Dangerous curve sign, low poly metal prop"> | **Dangerous curve sign**<br>[`dangerous_curve_sign.glb`](models/dangerous_curve_sign.glb) | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 68 | racing, town |
| <img src="previews/rustic_wooden_fence.jpg" width="96" alt="Rustic wooden fence, low poly wood prop"> | **Rustic wooden fence**<br>[`rustic_wooden_fence.glb`](models/rustic_wooden_fence.glb) | wood | 40 kg | yes, 5 pieces (120 N·s) | yes | 232 | racing |
| <img src="previews/white_picket_fence.jpg" width="96" alt="White picket fence, low poly wood prop"> | **White picket fence**<br>[`white_picket_fence.glb`](models/white_picket_fence.glb) | wood | 22 kg | yes, 7 pieces (66 N·s) | yes | 240 | racing, town |
| <img src="previews/hazard_tape_fence.jpg" width="96" alt="Hazard tape fence, low poly plastic prop"> | **Hazard tape fence**<br>[`hazard_tape_fence.glb`](models/hazard_tape_fence.glb) | plastic | 2.0 kg | yes, 4 pieces (5 N·s) | yes | 200 | racing, service park, town |
| <img src="previews/plastic_mesh_fence.jpg" width="96" alt="Plastic mesh fence, low poly plastic prop"> | **Plastic mesh fence**<br>[`plastic_mesh_fence.glb`](models/plastic_mesh_fence.glb) | plastic | 4.0 kg | yes, 2 pieces (12 N·s) | yes | 208 | racing, service park |
| <img src="previews/plastic_barrier_red.jpg" width="96" alt="Red plastic barrier, low poly plastic prop"> | **Red plastic barrier**<br>[`plastic_barrier_red.glb`](models/plastic_barrier_red.glb) | plastic | 45 kg | no | no | 188 | racing, service park, town |
| <img src="previews/plastic_barrier_white.jpg" width="96" alt="White plastic barrier, low poly plastic prop"> | **White plastic barrier**<br>[`plastic_barrier_white.glb`](models/plastic_barrier_white.glb) | plastic | 45 kg | no | no | 188 | racing, service park, town |
| <img src="previews/concrete_barrier.jpg" width="96" alt="Concrete barrier, low poly concrete prop"> | **Concrete barrier**<br>[`concrete_barrier.glb`](models/concrete_barrier.glb) | concrete | 900 kg | no | no | 40 | racing, town, service park |
| <img src="previews/metal_drum_blue.jpg" width="96" alt="Blue metal drum, low poly metal prop"> | **Blue metal drum**<br>[`metal_drum_blue.glb`](models/metal_drum_blue.glb) | metal | 18 kg | no | yes | 264 | racing, service park, town |
| <img src="previews/metal_drum_rusty.jpg" width="96" alt="Rusty drum, low poly metal prop"> | **Rusty drum**<br>[`metal_drum_rusty.glb`](models/metal_drum_rusty.glb) | metal | 18 kg | no | yes | 264 | racing, service park |
| <img src="previews/striped_signal_drum.jpg" width="96" alt="Signal drum, low poly plastic prop"> | **Signal drum**<br>[`striped_signal_drum.glb`](models/striped_signal_drum.glb) | plastic | 9.0 kg | no | yes | 216 | racing, town |
| <img src="previews/plastic_drum.jpg" width="96" alt="Plastic drum, low poly plastic prop"> | **Plastic drum**<br>[`plastic_drum.glb`](models/plastic_drum.glb) | plastic | 12 kg | no | yes | 144 | racing, service park |
| <img src="previews/wooden_box.jpg" width="96" alt="Wooden box, low poly wood prop"> | **Wooden box**<br>[`wooden_box.glb`](models/wooden_box.glb) | wood | 14 kg | yes, 6 pieces (42 N·s) | yes | 720 | racing, service park, town |
| <img src="previews/wooden_crate_large.jpg" width="96" alt="Large wooden crate, low poly wood prop"> | **Large wooden crate**<br>[`wooden_crate_large.glb`](models/wooden_crate_large.glb) | wood | 40 kg | yes, 6 pieces (120 N·s) | yes | 940 | racing, service park |
| <img src="previews/cardboard_box.jpg" width="96" alt="Cardboard box, low poly cardboard prop"> | **Cardboard box**<br>[`cardboard_box.glb`](models/cardboard_box.glb) | cardboard | 2.0 kg | yes, 4 pieces (5 N·s) | yes | 68 | racing, service park, town |
| <img src="previews/cardboard_box_large.jpg" width="96" alt="Large cardboard box, low poly cardboard prop"> | **Large cardboard box**<br>[`cardboard_box_large.glb`](models/cardboard_box_large.glb) | cardboard | 4.0 kg | yes, 4 pieces (10 N·s) | yes | 68 | racing, service park, town |
| <img src="previews/cardboard_box_stack.jpg" width="96" alt="Stack of cardboard boxes, low poly cardboard prop"> | **Stack of cardboard boxes**<br>[`cardboard_box_stack.glb`](models/cardboard_box_stack.glb) | cardboard | 7.0 kg | yes, 3 pieces (11 N·s) | yes | 168 | racing, service park, town |
| <img src="previews/wooden_pallet.jpg" width="96" alt="Wooden pallet, low poly wood prop"> | **Wooden pallet**<br>[`wooden_pallet.glb`](models/wooden_pallet.glb) | wood | 22 kg | yes, 6 pieces (77 N·s) | yes | 376 | racing, service park, town |
| <img src="previews/pallet_stack.jpg" width="96" alt="Stack of pallets, low poly wood prop"> | **Stack of pallets**<br>[`pallet_stack.glb`](models/pallet_stack.glb) | wood | 88 kg | yes, 4 pieces (176 N·s) | no | 1,408 | racing, service park |
| <img src="previews/bush.jpg" width="96" alt="Bush, low poly foliage prop"> | **Bush**<br>[`bush.glb`](models/bush.glb) | foliage | 6.0 kg | yes, 4 pieces (18 N·s) | yes | 60 | racing, town, dealership |
| <img src="previews/flowering_bush.jpg" width="96" alt="Flowering bush, low poly foliage prop"> | **Flowering bush**<br>[`flowering_bush.glb`](models/flowering_bush.glb) | foliage | 6.0 kg | yes, 4 pieces (18 N·s) | yes | 200 | racing, town, dealership |
| <img src="previews/dry_bush.jpg" width="96" alt="Dry bush, low poly foliage prop"> | **Dry bush**<br>[`dry_bush.glb`](models/dry_bush.glb) | foliage | 3.0 kg | yes, 4 pieces (9 N·s) | yes | 132 | racing |
| <img src="previews/sapling_leafy.jpg" width="96" alt="Leafy sapling, low poly foliage prop"> | **Leafy sapling**<br>[`sapling_leafy.glb`](models/sapling_leafy.glb) | foliage | 35 kg | yes, 4 pieces (77 N·s) | yes | 108 | racing, town, dealership |
| <img src="previews/sapling_pine.jpg" width="96" alt="Pine sapling, low poly foliage prop"> | **Pine sapling**<br>[`sapling_pine.glb`](models/sapling_pine.glb) | foliage | 40 kg | yes, 4 pieces (88 N·s) | yes | 132 | racing |
| <img src="previews/sapling_dry.jpg" width="96" alt="Dry sapling, low poly foliage prop"> | **Dry sapling**<br>[`sapling_dry.glb`](models/sapling_dry.glb) | foliage | 18 kg | yes, 4 pieces (36 N·s) | yes | 108 | racing |
| <img src="previews/staked_seedling.jpg" width="96" alt="Staked seedling, low poly foliage prop"> | **Staked seedling**<br>[`staked_seedling.glb`](models/staked_seedling.glb) | foliage | 5.0 kg | yes, 2 pieces (10 N·s) | yes | 68 | racing, town, dealership |
| <img src="previews/palm_tree_small.jpg" width="96" alt="Small palm tree, low poly foliage prop"> | **Small palm tree**<br>[`palm_tree_small.glb`](models/palm_tree_small.glb) | foliage | 30 kg | yes, 5 pieces (66 N·s) | yes | 124 | racing, town, dealership |
| <img src="previews/cactus.jpg" width="96" alt="Cactus, low poly foliage prop"> | **Cactus**<br>[`cactus.glb`](models/cactus.glb) | foliage | 40 kg | yes, 3 pieces (100 N·s) | yes | 188 | racing |
| <img src="previews/log_small.jpg" width="96" alt="Small log, low poly wood prop"> | **Small log**<br>[`log_small.glb`](models/log_small.glb) | wood | 110 kg | no | no | 80 | racing |
| <img src="previews/log_large.jpg" width="96" alt="Large log, low poly wood prop"> | **Large log**<br>[`log_large.glb`](models/log_large.glb) | wood | 600 kg | no | no | 100 | racing |
| <img src="previews/log_pile.jpg" width="96" alt="Log pile, low poly wood prop"> | **Log pile**<br>[`log_pile.glb`](models/log_pile.glb) | wood | 1,200 kg | yes, 6 pieces (4,800 N·s) | no | 528 | racing |
| <img src="previews/tree_stump.jpg" width="96" alt="Tree stump, low poly wood prop"> | **Tree stump**<br>[`tree_stump.glb`](models/tree_stump.glb) | wood | 220 kg | no | no | 160 | racing |
| <img src="previews/rock_small.jpg" width="96" alt="Small rock, low poly stone prop"> | **Small rock**<br>[`rock_small.glb`](models/rock_small.glb) | stone | 45 kg | no | no | 20 | racing, town |
| <img src="previews/rock_medium.jpg" width="96" alt="Medium rock, low poly stone prop"> | **Medium rock**<br>[`rock_medium.glb`](models/rock_medium.glb) | stone | 320 kg | no | no | 40 | racing |
| <img src="previews/stone_slab.jpg" width="96" alt="Stone slab, low poly stone prop"> | **Stone slab**<br>[`stone_slab.glb`](models/stone_slab.glb) | stone | 500 kg | no | no | 20 | racing, dealership |
| <img src="previews/rock_pile.jpg" width="96" alt="Rock pile, low poly stone prop"> | **Rock pile**<br>[`rock_pile.glb`](models/rock_pile.glb) | stone | 80 kg | yes, 4 pieces (160 N·s) | no | 80 | racing |
| <img src="previews/milk_churn.jpg" width="96" alt="Milk churn, low poly metal prop"> | **Milk churn**<br>[`milk_churn.glb`](models/milk_churn.glb) | metal | 9.0 kg | no | yes | 164 | racing, service park |
| <img src="previews/marker_flag.jpg" width="96" alt="Marker flag, low poly plastic prop"> | **Marker flag**<br>[`marker_flag.glb`](models/marker_flag.glb) | plastic | 1.2 kg | yes, 2 pieces (4 N·s) | yes | 28 | racing |
| <img src="previews/checkered_flag.jpg" width="96" alt="Checkered flag, low poly fabric prop"> | **Checkered flag**<br>[`checkered_flag.glb`](models/checkered_flag.glb) | fabric | 1.5 kg | yes, 2 pieces (5 N·s) | yes | 164 | racing, service park |
| <img src="previews/pennant_bunting.jpg" width="96" alt="String of pennants, low poly fabric prop"> | **String of pennants**<br>[`pennant_bunting.glb`](models/pennant_bunting.glb) | fabric | 3.0 kg | yes, 5 pieces (8 N·s) | yes | 116 | racing, service park, town |
| <img src="previews/countdown_sign_3_bars.jpg" width="96" alt="Countdown sign (3 bars), low poly wood prop"> | **Countdown sign (3 bars)**<br>[`countdown_sign_3_bars.glb`](models/countdown_sign_3_bars.glb) | wood | 9.0 kg | yes, 2 pieces (27 N·s) | yes | 124 | racing |
| <img src="previews/countdown_sign_2_bars.jpg" width="96" alt="Countdown sign (2 bars), low poly wood prop"> | **Countdown sign (2 bars)**<br>[`countdown_sign_2_bars.glb`](models/countdown_sign_2_bars.glb) | wood | 9.0 kg | yes, 2 pieces (27 N·s) | yes | 112 | racing |
| <img src="previews/countdown_sign_1_bar.jpg" width="96" alt="Countdown sign (1 bar), low poly wood prop"> | **Countdown sign (1 bar)**<br>[`countdown_sign_1_bar.glb`](models/countdown_sign_1_bar.glb) | wood | 9.0 kg | yes, 2 pieces (27 N·s) | yes | 100 | racing |
| <img src="previews/scarecrow.jpg" width="96" alt="Scarecrow, low poly fabric prop"> | **Scarecrow**<br>[`scarecrow.glb`](models/scarecrow.glb) | fabric | 12 kg | yes, 3 pieces (30 N·s) | yes | 204 | racing |
| <img src="previews/wheelbarrow.jpg" width="96" alt="Wheelbarrow, low poly metal prop"> | **Wheelbarrow**<br>[`wheelbarrow.glb`](models/wheelbarrow.glb) | metal | 18 kg | no | yes | 256 | racing, service park, town |
| <img src="previews/striped_sawhorse.jpg" width="96" alt="Striped sawhorse, low poly wood prop"> | **Striped sawhorse**<br>[`striped_sawhorse.glb`](models/striped_sawhorse.glb) | wood | 10 kg | yes, 3 pieces (30 N·s) | yes | 172 | racing, town, service park |
| <img src="previews/roadworks_sawhorse.jpg" width="96" alt="Roadworks sawhorse, low poly plastic prop"> | **Roadworks sawhorse**<br>[`roadworks_sawhorse.glb`](models/roadworks_sawhorse.glb) | plastic | 7.0 kg | yes, 4 pieces (21 N·s) | yes | 192 | racing, town |
| <img src="previews/sandbag.jpg" width="96" alt="Sandbag, low poly fabric prop"> | **Sandbag**<br>[`sandbag.glb`](models/sandbag.glb) | fabric | 25 kg | no | yes | 88 | racing, service park |
| <img src="previews/sandbag_wall.jpg" width="96" alt="Sandbag wall, low poly fabric prop"> | **Sandbag wall**<br>[`sandbag_wall.glb`](models/sandbag_wall.glb) | fabric | 150 kg | yes, 6 pieces (300 N·s) | no | 264 | racing, service park |
| <img src="previews/light_tower.jpg" width="96" alt="Light tower, low poly metal prop"> | **Light tower**<br>[`light_tower.glb`](models/light_tower.glb) | metal | 450 kg | no | no | 728 | racing, service park |
| <img src="previews/timing_totem.jpg" width="96" alt="Timing totem, low poly metal prop"> | **Timing totem**<br>[`timing_totem.glb`](models/timing_totem.glb) | metal | 18 kg | yes, 2 pieces (108 N·s) | yes | 160 | racing, service park |
| <img src="previews/checkpoint_sign.jpg" width="96" alt="Checkpoint sign, low poly wood prop"> | **Checkpoint sign**<br>[`checkpoint_sign.glb`](models/checkpoint_sign.glb) | wood | 14 kg | yes, 3 pieces (42 N·s) | yes | 140 | racing, service park |
| <img src="previews/steel_guard_rail.jpg" width="96" alt="Steel guard rail, low poly metal prop"> | **Steel guard rail**<br>[`steel_guard_rail.glb`](models/steel_guard_rail.glb) | metal | 600 kg | yes, 3 pieces (4,200 N·s) | no | 140 | racing, town |
| <img src="previews/steel_guard_rail_end.jpg" width="96" alt="Steel guard rail end, low poly metal prop"> | **Steel guard rail end**<br>[`steel_guard_rail_end.glb`](models/steel_guard_rail_end.glb) | metal | 200 kg | yes, 3 pieces (1,400 N·s) | no | 220 | racing, town |
| <img src="previews/arrow_board_trailer.jpg" width="96" alt="Trailer with arrow board, low poly metal prop"> | **Trailer with arrow board**<br>[`arrow_board_trailer.glb`](models/arrow_board_trailer.glb) | metal | 350 kg | yes, 2 pieces (2,800 N·s) | no | 350 | racing, town, service park |
| <img src="previews/roadworks_detour_sign.jpg" width="96" alt="Roadworks detour sign, low poly metal prop"> | **Roadworks detour sign**<br>[`roadworks_detour_sign.glb`](models/roadworks_detour_sign.glb) | metal | 14 kg | yes, 2 pieces (140 N·s) | yes | 128 | racing, town |
| <img src="previews/railroad_crossbuck.jpg" width="96" alt="Level crossing cross, low poly metal prop"> | **Level crossing cross**<br>[`railroad_crossbuck.glb`](models/railroad_crossbuck.glb) | metal | 15 kg | yes, 2 pieces (150 N·s) | yes | 72 | racing, town |
| <img src="previews/train_crossing_sign.jpg" width="96" alt="Train crossing sign, low poly metal prop"> | **Train crossing sign**<br>[`train_crossing_sign.glb`](models/train_crossing_sign.glb) | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 172 | racing, town |
| <img src="previews/steep_descent_sign.jpg" width="96" alt="Steep descent sign, low poly metal prop"> | **Steep descent sign**<br>[`steep_descent_sign.glb`](models/steep_descent_sign.glb) | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 60 | racing, town |
| <img src="previews/narrow_road_sign.jpg" width="96" alt="Narrow road sign, low poly metal prop"> | **Narrow road sign**<br>[`narrow_road_sign.glb`](models/narrow_road_sign.glb) | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 96 | racing, town |
| <img src="previews/slippery_road_sign.jpg" width="96" alt="Slippery road sign, low poly metal prop"> | **Slippery road sign**<br>[`slippery_road_sign.glb`](models/slippery_road_sign.glb) | metal | 12 kg | yes, 2 pieces (120 N·s) | yes | 136 | racing, town |
| <img src="previews/tumbleweed.jpg" width="96" alt="Tumbleweed, low poly foliage prop"> | **Tumbleweed**<br>[`tumbleweed.glb`](models/tumbleweed.glb) | foliage | 1.5 kg | no | yes | 356 | racing |
| <img src="previews/fern_large.jpg" width="96" alt="Large fern, low poly foliage prop"> | **Large fern**<br>[`fern_large.glb`](models/fern_large.glb) | foliage | 5.0 kg | yes, 4 pieces (15 N·s) | yes | 178 | racing, town, dealership |
| <img src="previews/broadleaf_clump.jpg" width="96" alt="Broad-leaf clump, low poly foliage prop"> | **Broad-leaf clump**<br>[`broadleaf_clump.glb`](models/broadleaf_clump.glb) | foliage | 8.0 kg | yes, 4 pieces (24 N·s) | yes | 182 | racing, town, dealership |
| <img src="previews/trimmed_hedge.jpg" width="96" alt="Trimmed hedge, low poly foliage prop"> | **Trimmed hedge**<br>[`trimmed_hedge.glb`](models/trimmed_hedge.glb) | foliage | 60 kg | yes, 3 pieces (150 N·s) | no | 244 | racing, town |
| <img src="previews/telegraph_pole.jpg" width="96" alt="Telegraph pole, low poly wood prop"> | **Telegraph pole**<br>[`telegraph_pole.glb`](models/telegraph_pole.glb) | wood | 400 kg | no | no | 448 | racing |
| <img src="previews/jump_ramp.jpg" width="96" alt="Jump ramp, low poly wood prop"> | **Jump ramp**<br>[`jump_ramp.glb`](models/jump_ramp.glb) | wood | 260 kg | yes, 7 pieces (1,300 N·s) | no | 372 | racing |
| <img src="previews/podium_three_step.jpg" width="96" alt="Three-step podium, low poly wood prop"> | **Three-step podium**<br>[`podium_three_step.glb`](models/podium_three_step.glb) | wood | 220 kg | no | no | 440 | racing, service park, town |
| <img src="previews/inflatable_start_arch.jpg" width="96" alt="Inflatable start arch, low poly fabric prop"> | **Inflatable start arch**<br>[`inflatable_start_arch.glb`](models/inflatable_start_arch.glb) | fabric | 70 kg | no | no | 472 | racing, service park |
| <img src="previews/timing_table_parasol.jpg" width="96" alt="Timing table with parasol, low poly plastic prop"> | **Timing table with parasol**<br>[`timing_table_parasol.glb`](models/timing_table_parasol.glb) | plastic | 30 kg | yes, 4 pieces (180 N·s) | yes | 416 | racing, service park |
| <img src="previews/windsock.jpg" width="96" alt="Windsock on a mast, low poly fabric prop"> | **Windsock on a mast**<br>[`windsock.glb`](models/windsock.glb) | fabric | 60 kg | no | no | 256 | racing, service park |
| <img src="previews/pa_speaker_tripod.jpg" width="96" alt="PA speaker on a tripod, low poly plastic prop"> | **PA speaker on a tripod**<br>[`pa_speaker_tripod.glb`](models/pa_speaker_tripod.glb) | plastic | 19 kg | no | yes | 296 | racing, service park, town |

## Service park

Tools, jacks, compressor, generator, chairs, folding tables, water jugs, coolers, wheels, bodywork parts, tents and shelves from the team's service park and pit area. 26 props.

![Service park: 26 props](docs/service-park.jpg)

| Preview | Prop | Material | Mass | Breaks | Flies | Triangles | Used in |
|---|---|---|---|---|---|---|---|
| <img src="previews/toolbox.jpg" width="96" alt="Toolbox, low poly metal prop"> | **Toolbox**<br>[`toolbox.glb`](models/toolbox.glb) | metal | 12 kg | no | yes | 136 | service park, racing |
| <img src="previews/tool_cart.jpg" width="96" alt="Tool cart, low poly metal prop"> | **Tool cart**<br>[`tool_cart.glb`](models/tool_cart.glb) | metal | 70 kg | no | no | 372 | service park |
| <img src="previews/hydraulic_floor_jack.jpg" width="96" alt="Hydraulic jack, low poly metal prop"> | **Hydraulic jack**<br>[`hydraulic_floor_jack.glb`](models/hydraulic_floor_jack.glb) | metal | 32 kg | no | yes | 256 | service park |
| <img src="previews/jack_stand.jpg" width="96" alt="Jack stand, low poly metal prop"> | **Jack stand**<br>[`jack_stand.glb`](models/jack_stand.glb) | metal | 6.0 kg | no | yes | 84 | service park |
| <img src="previews/air_compressor.jpg" width="96" alt="Air compressor, low poly metal prop"> | **Air compressor**<br>[`air_compressor.glb`](models/air_compressor.glb) | metal | 45 kg | no | no | 376 | service park, town |
| <img src="previews/portable_generator.jpg" width="96" alt="Portable generator, low poly metal prop"> | **Portable generator**<br>[`portable_generator.glb`](models/portable_generator.glb) | metal | 85 kg | no | no | 252 | service park, racing |
| <img src="previews/folding_chair.jpg" width="96" alt="Folding chair, low poly metal prop"> | **Folding chair**<br>[`folding_chair.glb`](models/folding_chair.glb) | metal | 4.0 kg | no | yes | 88 | service park, racing, town |
| <img src="previews/plastic_chair.jpg" width="96" alt="Plastic chair, low poly plastic prop"> | **Plastic chair**<br>[`plastic_chair.glb`](models/plastic_chair.glb) | plastic | 3.0 kg | no | yes | 204 | service park, town, racing |
| <img src="previews/folding_table.jpg" width="96" alt="Folding table, low poly plastic prop"> | **Folding table**<br>[`folding_table.glb`](models/folding_table.glb) | plastic | 14 kg | no | yes | 156 | service park, racing, town |
| <img src="previews/water_jug.jpg" width="96" alt="Water jug, low poly plastic prop"> | **Water jug**<br>[`water_jug.glb`](models/water_jug.glb) | plastic | 20 kg | no | yes | 204 | service park, town, dealership |
| <img src="previews/fuel_can.jpg" width="96" alt="Fuel can, low poly metal prop"> | **Fuel can**<br>[`fuel_can.glb`](models/fuel_can.glb) | metal | 5.0 kg | no | yes | 100 | service park, racing |
| <img src="previews/cooler_box.jpg" width="96" alt="Cooler, low poly plastic prop"> | **Cooler**<br>[`cooler_box.glb`](models/cooler_box.glb) | plastic | 7.0 kg | no | yes | 112 | service park, town, racing |
| <img src="previews/rally_wheel.jpg" width="96" alt="Rally wheel, low poly rubber prop"> | **Rally wheel**<br>[`rally_wheel.glb`](models/rally_wheel.glb) | rubber | 18 kg | no | yes | 192 | service park, dealership, racing |
| <img src="previews/wheel_stack.jpg" width="96" alt="Stack of wheels, low poly rubber prop"> | **Stack of wheels**<br>[`wheel_stack.glb`](models/wheel_stack.glb) | rubber | 72 kg | yes, 4 pieces (216 N·s) | no | 768 | service park, racing |
| <img src="previews/spare_bumper.jpg" width="96" alt="Spare bumper, low poly plastic prop"> | **Spare bumper**<br>[`spare_bumper.glb`](models/spare_bumper.glb) | plastic | 6.0 kg | no | yes | 392 | service park |
| <img src="previews/spare_hood.jpg" width="96" alt="Spare hood, low poly metal prop"> | **Spare hood**<br>[`spare_hood.glb`](models/spare_hood.glb) | metal | 12 kg | no | yes | 112 | service park |
| <img src="previews/folding_canopy_tent.jpg" width="96" alt="Folding tent, low poly fabric prop"> | **Folding tent**<br>[`folding_canopy_tent.glb`](models/folding_canopy_tent.glb) | fabric | 30 kg | yes, 5 pieces (180 N·s) | yes | 72 | service park, racing, town |
| <img src="previews/fire_extinguisher.jpg" width="96" alt="Fire extinguisher, low poly metal prop"> | **Fire extinguisher**<br>[`fire_extinguisher.glb`](models/fire_extinguisher.glb) | metal | 9.0 kg | no | yes | 108 | service park, dealership, town |
| <img src="previews/bucket.jpg" width="96" alt="Bucket, low poly plastic prop"> | **Bucket**<br>[`bucket.glb`](models/bucket.glb) | plastic | 1.0 kg | no | yes | 112 | service park, town, racing |
| <img src="previews/workbench.jpg" width="96" alt="Workbench, low poly wood prop"> | **Workbench**<br>[`workbench.glb`](models/workbench.glb) | wood | 45 kg | no | no | 192 | service park |
| <img src="previews/parts_shelf.jpg" width="96" alt="Parts shelf, low poly metal prop"> | **Parts shelf**<br>[`parts_shelf.glb`](models/parts_shelf.glb) | metal | 40 kg | no | yes | 316 | service park |
| <img src="previews/plastic_parts_bin.jpg" width="96" alt="Plastic parts box, low poly plastic prop"> | **Plastic parts box**<br>[`plastic_parts_bin.glb`](models/plastic_parts_bin.glb) | plastic | 3.0 kg | no | yes | 92 | service park, town |
| <img src="previews/coiled_hose.jpg" width="96" alt="Coiled hose, low poly plastic prop"> | **Coiled hose**<br>[`coiled_hose.glb`](models/coiled_hose.glb) | plastic | 8.0 kg | no | yes | 184 | service park, town |
| <img src="previews/feather_flag.jpg" width="96" alt="Feather flag, low poly fabric prop"> | **Feather flag**<br>[`feather_flag.glb`](models/feather_flag.glb) | fabric | 3.0 kg | no | yes | 120 | service park, dealership, racing |
| <img src="previews/service_park_board.jpg" width="96" alt="Service park board, low poly wood prop"> | **Service park board**<br>[`service_park_board.glb`](models/service_park_board.glb) | wood | 16 kg | yes, 4 pieces (48 N·s) | yes | 116 | service park, racing |
| <img src="previews/tire_rack.jpg" width="96" alt="Tire rack, low poly metal prop"> | **Tire rack**<br>[`tire_rack.glb`](models/tire_rack.glb) | metal | 60 kg | no | no | 624 | service park, dealership |

## Car dealership

Pots, sofas, armchairs, desks, totems, wheel and tire displays, turntable and office furniture for a car showroom. 17 props.

![Car dealership: 17 props](docs/car-dealership.jpg)

| Preview | Prop | Material | Mass | Breaks | Flies | Triangles | Used in |
|---|---|---|---|---|---|---|---|
| <img src="previews/potted_plant.jpg" width="96" alt="Potted plant, low poly concrete prop"> | **Potted plant**<br>[`potted_plant.glb`](models/potted_plant.glb) | concrete | 25 kg | no | yes | 100 | dealership, town |
| <img src="previews/tall_planter_grass.jpg" width="96" alt="Tall pot with grass, low poly concrete prop"> | **Tall pot with grass**<br>[`tall_planter_grass.glb`](models/tall_planter_grass.glb) | concrete | 40 kg | no | yes | 120 | dealership, town |
| <img src="previews/potted_palm.jpg" width="96" alt="Potted palm, low poly foliage prop"> | **Potted palm**<br>[`potted_palm.glb`](models/potted_palm.glb) | foliage | 30 kg | no | yes | 80 | dealership |
| <img src="previews/sofa_two_seat.jpg" width="96" alt="Two-seat sofa, low poly fabric prop"> | **Two-seat sofa**<br>[`sofa_two_seat.glb`](models/sofa_two_seat.glb) | fabric | 45 kg | no | no | 344 | dealership |
| <img src="previews/armchair.jpg" width="96" alt="Armchair, low poly fabric prop"> | **Armchair**<br>[`armchair.glb`](models/armchair.glb) | fabric | 25 kg | no | yes | 220 | dealership |
| <img src="previews/glass_coffee_table.jpg" width="96" alt="Glass coffee table, low poly glass prop"> | **Glass coffee table**<br>[`glass_coffee_table.glb`](models/glass_coffee_table.glb) | glass | 25 kg | yes, 4 pieces (50 N·s) | yes | 72 | dealership |
| <img src="previews/reception_desk.jpg" width="96" alt="Reception desk, low poly wood prop"> | **Reception desk**<br>[`reception_desk.glb`](models/reception_desk.glb) | wood | 140 kg | no | no | 136 | dealership |
| <img src="previews/information_totem.jpg" width="96" alt="Information totem, low poly metal prop"> | **Information totem**<br>[`information_totem.glb`](models/information_totem.glb) | metal | 40 kg | no | yes | 124 | dealership, town |
| <img src="previews/wheel_display_stand.jpg" width="96" alt="Wheel display, low poly metal prop"> | **Wheel display**<br>[`wheel_display_stand.glb`](models/wheel_display_stand.glb) | metal | 35 kg | no | yes | 664 | dealership, service park |
| <img src="previews/tire_display_tower.jpg" width="96" alt="Tire tower, low poly rubber prop"> | **Tire tower**<br>[`tire_display_tower.glb`](models/tire_display_tower.glb) | rubber | 60 kg | no | no | 672 | dealership, service park |
| <img src="previews/office_chair.jpg" width="96" alt="Office chair, low poly plastic prop"> | **Office chair**<br>[`office_chair.glb`](models/office_chair.glb) | plastic | 12 kg | no | yes | 292 | dealership |
| <img src="previews/sales_desk.jpg" width="96" alt="Salesperson desk, low poly wood prop"> | **Salesperson desk**<br>[`sales_desk.glb`](models/sales_desk.glb) | wood | 50 kg | no | no | 116 | dealership |
| <img src="previews/bar_stool.jpg" width="96" alt="Tall stool, low poly metal prop"> | **Tall stool**<br>[`bar_stool.glb`](models/bar_stool.glb) | metal | 5.0 kg | no | yes | 124 | dealership, town |
| <img src="previews/floor_lamp.jpg" width="96" alt="Floor lamp, low poly metal prop"> | **Floor lamp**<br>[`floor_lamp.glb`](models/floor_lamp.glb) | metal | 6.0 kg | no | yes | 140 | dealership |
| <img src="previews/glass_partition.jpg" width="96" alt="Glass partition, low poly glass prop"> | **Glass partition**<br>[`glass_partition.glb`](models/glass_partition.glb) | glass | 30 kg | yes, 6 pieces (60 N·s) | yes | 60 | dealership, town |
| <img src="previews/car_turntable.jpg" width="96" alt="Turntable, low poly metal prop"> | **Turntable**<br>[`car_turntable.glb`](models/car_turntable.glb) | metal | 400 kg | no | no | 336 | dealership |
| <img src="previews/rope_stanchion.jpg" width="96" alt="Rope stanchion, low poly metal prop"> | **Rope stanchion**<br>[`rope_stanchion.glb`](models/rope_stanchion.glb) | metal | 9.0 kg | yes, 3 pieces (36 N·s) | yes | 328 | dealership |

## Town and village

Benches, lamp posts, trash bins, hydrants, newsstands, traffic signs without text, bus stop, traffic light and whatever else decorates a town street, plus the country village: a popcorn cart, a well with a windlass, an ox cart and a clothesline. 28 props.

![Town and village: 28 props](docs/town-and-village.jpg)

| Preview | Prop | Material | Mass | Breaks | Flies | Triangles | Used in |
|---|---|---|---|---|---|---|---|
| <img src="previews/park_bench.jpg" width="96" alt="Park bench, low poly wood prop"> | **Park bench**<br>[`park_bench.glb`](models/park_bench.glb) | wood | 40 kg | yes, 6 pieces (160 N·s) | yes | 328 | town, dealership, service park |
| <img src="previews/street_lamp.jpg" width="96" alt="Street lamp, low poly metal prop"> | **Street lamp**<br>[`street_lamp.glb`](models/street_lamp.glb) | metal | 220 kg | no | no | 144 | town, dealership |
| <img src="previews/street_trash_bin.jpg" width="96" alt="Street trash bin, low poly metal prop"> | **Street trash bin**<br>[`street_trash_bin.glb`](models/street_trash_bin.glb) | metal | 15 kg | no | yes | 222 | town, dealership, service park |
| <img src="previews/wheeled_trash_container.jpg" width="96" alt="Wheeled trash container, low poly plastic prop"> | **Wheeled trash container**<br>[`wheeled_trash_container.glb`](models/wheeled_trash_container.glb) | plastic | 14 kg | no | yes | 136 | town, service park |
| <img src="previews/fire_hydrant.jpg" width="96" alt="Fire hydrant, low poly metal prop"> | **Fire hydrant**<br>[`fire_hydrant.glb`](models/fire_hydrant.glb) | metal | 90 kg | no | no | 268 | town |
| <img src="previews/magazine_stand.jpg" width="96" alt="Magazine stand, low poly metal prop"> | **Magazine stand**<br>[`magazine_stand.glb`](models/magazine_stand.glb) | metal | 380 kg | no | no | 400 | town |
| <img src="previews/octagonal_stop_sign.jpg" width="96" alt="Octagonal stop sign, low poly metal prop"> | **Octagonal stop sign**<br>[`octagonal_stop_sign.glb`](models/octagonal_stop_sign.glb) | metal | 10 kg | yes, 2 pieces (100 N·s) | yes | 92 | town, racing |
| <img src="previews/direction_arrow_sign.jpg" width="96" alt="Direction sign, low poly metal prop"> | **Direction sign**<br>[`direction_arrow_sign.glb`](models/direction_arrow_sign.glb) | metal | 10 kg | yes, 2 pieces (100 N·s) | yes | 60 | town, racing |
| <img src="previews/round_prohibition_sign.jpg" width="96" alt="Circular prohibition sign, low poly metal prop"> | **Circular prohibition sign**<br>[`round_prohibition_sign.glb`](models/round_prohibition_sign.glb) | metal | 10 kg | yes, 2 pieces (100 N·s) | yes | 148 | town |
| <img src="previews/traffic_light.jpg" width="96" alt="Traffic light, low poly metal prop"> | **Traffic light**<br>[`traffic_light.glb`](models/traffic_light.glb) | metal | 130 kg | no | no | 256 | town |
| <img src="previews/bollard.jpg" width="96" alt="Bollard, low poly concrete prop"> | **Bollard**<br>[`bollard.glb`](models/bollard.glb) | concrete | 60 kg | no | no | 80 | town, dealership |
| <img src="previews/concrete_planter.jpg" width="96" alt="Concrete planter, low poly concrete prop"> | **Concrete planter**<br>[`concrete_planter.glb`](models/concrete_planter.glb) | concrete | 420 kg | no | no | 116 | town, dealership |
| <img src="previews/mailbox.jpg" width="96" alt="Mailbox, low poly metal prop"> | **Mailbox**<br>[`mailbox.glb`](models/mailbox.glb) | metal | 15 kg | yes, 2 pieces (120 N·s) | yes | 120 | town |
| <img src="previews/bus_shelter.jpg" width="96" alt="Bus shelter, low poly metal prop"> | **Bus shelter**<br>[`bus_shelter.glb`](models/bus_shelter.glb) | metal | 320 kg | no | no | 152 | town |
| <img src="previews/bike_rack.jpg" width="96" alt="Bike rack, low poly metal prop"> | **Bike rack**<br>[`bike_rack.glb`](models/bike_rack.glb) | metal | 30 kg | no | yes | 252 | town, dealership |
| <img src="previews/construction_fence_panel.jpg" width="96" alt="Construction fence panel, low poly metal prop"> | **Construction fence panel**<br>[`construction_fence_panel.glb`](models/construction_fence_panel.glb) | metal | 18 kg | no | yes | 316 | town, service park, racing |
| <img src="previews/phone_booth.jpg" width="96" alt="Phone booth, low poly plastic prop"> | **Phone booth**<br>[`phone_booth.glb`](models/phone_booth.glb) | plastic | 50 kg | no | no | 224 | town |
| <img src="previews/shopping_cart.jpg" width="96" alt="Shopping cart, low poly metal prop"> | **Shopping cart**<br>[`shopping_cart.glb`](models/shopping_cart.glb) | metal | 14 kg | no | yes | 324 | town |
| <img src="previews/parking_meter.jpg" width="96" alt="Parking meter, low poly metal prop"> | **Parking meter**<br>[`parking_meter.glb`](models/parking_meter.glb) | metal | 25 kg | no | yes | 92 | town |
| <img src="previews/market_crate_fruit.jpg" width="96" alt="Market crate with fruit, low poly wood prop"> | **Market crate with fruit**<br>[`market_crate_fruit.glb`](models/market_crate_fruit.glb) | wood | 9.0 kg | yes, 5 pieces (27 N·s) | yes | 652 | town, racing |
| <img src="previews/wooden_barrel.jpg" width="96" alt="Wooden barrel, low poly wood prop"> | **Wooden barrel**<br>[`wooden_barrel.glb`](models/wooden_barrel.glb) | wood | 50 kg | yes, 4 pieces (250 N·s) | no | 216 | town, racing, service park |
| <img src="previews/bottle_crate.jpg" width="96" alt="Bottle crate, low poly glass prop"> | **Bottle crate**<br>[`bottle_crate.glb`](models/bottle_crate.glb) | glass | 14 kg | yes, 4 pieces (42 N·s) | yes | 620 | town, service park |
| <img src="previews/glass_panel_stand.jpg" width="96" alt="Glass panel on a stand, low poly glass prop"> | **Glass panel on a stand**<br>[`glass_panel_stand.glb`](models/glass_panel_stand.glb) | glass | 22 kg | yes, 4 pieces (44 N·s) | yes | 88 | town, service park |
| <img src="previews/ceramic_pot.jpg" width="96" alt="Ceramic pot, low poly concrete prop"> | **Ceramic pot**<br>[`ceramic_pot.glb`](models/ceramic_pot.glb) | concrete | 18 kg | yes, 4 pieces (54 N·s) | yes | 120 | town, dealership |
| <img src="previews/popcorn_cart.jpg" width="96" alt="Popcorn cart, low poly metal prop"> | **Popcorn cart**<br>[`popcorn_cart.glb`](models/popcorn_cart.glb) | metal | 85 kg | no | no | 1,076 | town, service park |
| <img src="previews/village_well_windlass.jpg" width="96" alt="Village well with windlass, low poly stone prop"> | **Village well with windlass**<br>[`village_well_windlass.glb`](models/village_well_windlass.glb) | stone | 950 kg | no | no | 700 | town |
| <img src="previews/ox_cart.jpg" width="96" alt="Ox cart, low poly wood prop"> | **Ox cart**<br>[`ox_cart.glb`](models/ox_cart.glb) | wood | 450 kg | yes, 4 pieces (2,250 N·s) | no | 864 | town, racing |
| <img src="previews/clothesline_laundry.jpg" width="96" alt="Clothesline with laundry, low poly fabric prop"> | **Clothesline with laundry**<br>[`clothesline_laundry.glb`](models/clothesline_laundry.glb) | fabric | 14 kg | yes, 6 pieces (42 N·s) | yes | 464 | town |

## Folders

- `models/<id>.glb`: the prop ready for real-time use, with the `Whole` object and, on breakable props, the `Piece_NN` pieces.
- `textures/prop_<material>.png`: the 64×64 px textures of each material (the same ones embedded in the `.glb` files).
- `previews/<id>.jpg`: a three-quarter view of each prop.
- `catalog.json`: all props with name (English and Portuguese), section, description, material, mass, resistance, pieces, collider, dimensions, triangles and file paths.
- `docs/`: the mosaic with all the props (`all-props.jpg`) and one mosaic per section.
- `llms.txt`: the prop list in plain text, for search tools and assistants.

## How to use the models

- Meters, Y axis up. The front of the prop points to +Z. The origin is on the ground, at the center of the base.
- The `Whole` object is the assembled prop. On breakable props, the pieces `Piece_00`, `Piece_01`... come in the same file, each with its origin at its own center and positioned where it sits in the assembled prop: hide the pieces while the prop is whole.
- The color is in the vertex color (`COLOR_0`) and each material's texture is gray: the material multiplies the two. Turn vertex colors on in the material if your program does not do it by itself. Matte materials match the look: simple diffuse, bilinear filtering and distance fog.
- Many identical props in one scene: draw with instancing (one draw call per prop type).

Example in JavaScript, with the glTF loader of your 3D web library:

```js
const catalog = await (await fetch("catalog.json")).json();
const def = catalog.models.find((p) => p.id === "wooden_box");
const glb = await gltfLoader.loadAsync(def.file);
const whole = glb.scene.getObjectByName("Whole");
const pieces = glb.scene.children.filter((o) => o.name.startsWith("Piece_"));
for (const p of pieces) p.visible = false; // they only show up when the prop breaks
scene.add(glb.scene);
```

## Physics: knocking over, throwing and breaking

`catalog.json` gives what the physics needs for each prop:

- `mass_kg` and `flies_when_hit` (light enough to go flying when a car hits it); `fixed` (only on those planted in the ground, like the telegraph pole): a fixed body, which stops the car and does not move;
- `collider`: a simple shape in the prop's space, `box` (`center`, `half_extents`), `cylinder` (`center`, `radius`, `half_height`) or `sphere` (`center`, `radius`). On the jump ramp and the start arch the box is only the outline: to let a car drive up the ramp or under the arch, use the mesh as the collider;
- `breakable` and `impact_resistance_ns`: the impulse, in N·s (kg·m/s), that breaks the prop. A simple rule that works well: at each physics step, if `mass × the prop's velocity change in the step` exceeds the resistance, the prop breaks;
- `pieces`: for each piece, the node (`Piece_NN`), the `center` in the prop's space, the half-extents of the box (`half_extents`) and the `mass_kg`. When it breaks, remove the whole prop's body and create one body per piece at the rotated position of the prop (prop position + rotation × `center`), with the prop's velocity (plus its spin) and a small push away from the center. Light pieces can disappear after a few seconds.

Tips from the game where the props were born:

- Create the props asleep and without gravity, a few centimeters above the ground, and turn gravity on only when something touches them: this way hundreds of props at the roadside cost nothing until they are hit, and the thin ones (stakes, signs, saplings) do not topple on their own on a slope.
- Pieces do not need to collide with each other or with whole props: only with the ground and the cars.
- The car's suspension rays should ignore the props, so the car does not "climb" onto a cone.
- Heavy ones (logs, hay rolls, concrete barriers, rocks) hold the car back; light ones (cones, cardboard boxes, stakes) hardly slow it down.

## FAQ

### What format are the props in?

Binary glTF 2.0 (`.glb`), one file per prop, with meshes, material and texture embedded. The textures are also available as loose PNG files in the `textures/` folder.

### Can I import them into any game engine or 3D program?

Yes, into any engine, web library or 3D editor that reads glTF 2.0. There are no proprietary extensions: only meshes, vertex colors, a simple material and a PNG texture.

### Can I use them in a commercial game?

Yes. The props are in the public domain (CC0 1.0): use, modify and redistribute without asking for permission or giving credit. Credit is welcome (see [`CITATION.cff`](CITATION.cff)).

### Do the props carry brands or company text?

No. Signs, totems, newsstands, the podium and packaging are generic, with no real company logo, brand, number or text.

### How do I know which ones break and into how many pieces?

In [`catalog.json`](catalog.json): `breakable`, `impact_resistance_ns`, `piece_count` and the `pieces` list of each prop. In the tables above, the Breaks column shows the number of pieces and the resistance.

### I used an earlier version of this pack. What changed?

Since December 2026 the pack has a new name and everything is in English: the folders (`models/`, `previews/`, `textures/`), the ids and file names (`wooden_box.glb`), the fields of `catalog.json` and the objects inside the `.glb` files (`Whole`, `Piece_NN`). The models are the same, and every prop in the catalog keeps its old id in `former_id`.

### How were they made?

By script, one prop per recipe, with chamfered shapes, vertex colors and small textures painted per material; the pieces come from the model's groups (planks, boxes of a stack) or from slices of the whole object.

## License

[CC0 1.0 Universal](LICENSE): public domain. Credit to Kayque Rotondo is welcome.

## How to cite

The citation metadata is in [`CITATION.cff`](CITATION.cff).
