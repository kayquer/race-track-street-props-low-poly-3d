# Race Track & Street Props Low Poly 3D: 166 props 3D low poly quebráveis para pista de corrida, beira de estrada e rua (glTF/GLB, CC0)

🇬🇧 [English](README.md) · 🇧🇷 **Português** · 🇪🇸 [Español](README.es.md)

![Mosaico com os 166 props low poly: cones, fardos de feno, pneus, placas de curva, cercas, caixas, paletes, arvoretas, pedras, rampa de salto, pódio, ferramentas, cadeiras, móveis de loja, bancos, postes, hidrantes, carrinho de pipoca e carro de boi](docs/all-props.jpg)

https://github.com/user-attachments/assets/b5d738ac-eb3c-40ea-8ed1-9341df787d7e

▶️ **[Assista ao vídeo no YouTube](https://www.youtube.com/watch?v=5mKvgGSDqMs)** · ⬇️ **[Baixe o zip na página do pacote](https://kkyqr.itch.io/race-track-street-props-low-poly-3d)** (grátis, doação opcional)

**Race Track & Street Props Low Poly 3D** é um pacote gratuito de 166 modelos 3D low poly de objetos de cenário para jogos de corrida e de direção, com o visual retrô dos consoles de 64 bits: beira de estágio de rali e de pista, largada e chegada, parque de apoio da equipe, concessionária, rua de cidade e vila do interior. Cada prop é um arquivo glTF 2.0 binário (`.glb`) de 6,0 a 144,7 KB, com 20 a 1.408 triângulos (234 em média), cor por vértice e uma textura pequena de 64×64 px por material, com filtro bilinear. **85 deles quebram**: o mesmo arquivo traz o objeto inteiro e os pedaços pré-fraturados, e o catálogo traz massa, resistência ao impacto, colisor e os pedaços de cada um, para a física do seu jogo derrubar, arremessar e quebrar os objetos. 156 props vêm de um jogo de rali em desenvolvimento e 10 foram feitos só para este pacote; tudo é genérico, sem marca, logotipo ou texto de empresa real.

## Resumo

| | |
|---|---|
| Props | 166: corrida e beira de estrada (95) · parque de apoio (26) · concessionária (17) · cidade e vila (28) |
| Formato | glTF 2.0 binário (`.glb`), um prop por arquivo, texturas embutidas (também em PNG em `textures/`) |
| Triângulos por prop | 20 a 1.408 (média 234) |
| Tamanho | 6,0 a 144,7 KB por arquivo |
| Quebráveis | 85, com 2 a 7 pedaços pré-fraturados |
| Massas | 1 a 1.200 kg |
| Materiais | metal 51, madeira 34, plástico 25, vegetal 14, tecido 12, borracha 7, concreto 7, pedra 5, palha 4, vidro 4, papelão 3 |
| Texturas | uma por material, 64×64 px, em tons de cinza (a cor vem da cor por vértice) |
| Escala e eixos | metros, Y para cima, frente em +Z, origem no chão, no centro |
| Objetos | `Whole` (o prop montado) e, nos quebráveis, `Piece_00`, `Piece_01`... |
| Catálogo | [`catalog.json`](catalog.json): nome, seção, descrição, massa, colisor, resistência e pedaços de cada prop, em inglês e português |
| Autor | Kayque Rotondo |
| Licença | domínio público, [CC0 1.0](LICENSE) |

## Corrida e beira de estrada

Cones, fardos de feno, pneus, madeiras-guia, placas de curva e de advertência, balizas de quilometragem, cercas, cercas vivas, defensas metálicas, sinalização de obra e de passagem de nível, postes de telégrafo, barreiras, tambores, caixas, paletes, arvoretas, arbustos, samambaias, rolos de capim seco, toras e pedras: o que fica na beira de um estágio de rali e pode ser atropelado. E o que monta a largada e a chegada: rampa de salto, pódio, arco inflável, mesa de cronometragem, biruta e caixa de som. 95 props.

![Corrida e beira de estrada: 95 props](docs/racing-and-roadside.jpg)

| Prévia | Prop | Material | Massa | Quebra | Voa | Triângulos | Onde serve |
|---|---|---|---|---|---|---|---|
| <img src="previews/traffic_cone.jpg" width="96" alt="Cone de trânsito, prop low poly de plástico"> | **Cone de trânsito**<br>[`traffic_cone.glb`](models/traffic_cone.glb) | plástico | 3,0 kg | não | sim | 184 | corrida, parque de apoio, cidade |
| <img src="previews/traffic_cone_small.jpg" width="96" alt="Cone pequeno, prop low poly de plástico"> | **Cone pequeno**<br>[`traffic_cone_small.glb`](models/traffic_cone_small.glb) | plástico | 1,2 kg | não | sim | 108 | corrida, parque de apoio |
| <img src="previews/tubular_delineator.jpg" width="96" alt="Delineador tubular, prop low poly de plástico"> | **Delineador tubular**<br>[`tubular_delineator.glb`](models/tubular_delineator.glb) | plástico | 4,0 kg | não | sim | 136 | corrida, cidade |
| <img src="previews/hay_bale_small.jpg" width="96" alt="Fardo de feno pequeno, prop low poly de palha"> | **Fardo de feno pequeno**<br>[`hay_bale_small.glb`](models/hay_bale_small.glb) | palha | 22 kg | sim, 3 pedaços (110 N·s) | sim | 68 | corrida, parque de apoio |
| <img src="previews/hay_bale_large.jpg" width="96" alt="Fardo de feno grande, prop low poly de palha"> | **Fardo de feno grande**<br>[`hay_bale_large.glb`](models/hay_bale_large.glb) | palha | 380 kg | sim, 4 pedaços (1.900 N·s) | não | 80 | corrida |
| <img src="previews/round_hay_bale.jpg" width="96" alt="Rolo de feno, prop low poly de palha"> | **Rolo de feno**<br>[`round_hay_bale.glb`](models/round_hay_bale.glb) | palha | 300 kg | sim, 4 pedaços (1.800 N·s) | não | 96 | corrida |
| <img src="previews/hay_bale_stack.jpg" width="96" alt="Pilha de fardos, prop low poly de palha"> | **Pilha de fardos**<br>[`hay_bale_stack.glb`](models/hay_bale_stack.glb) | palha | 66 kg | sim, 3 pedaços (165 N·s) | não | 204 | corrida, parque de apoio |
| <img src="previews/tire_stack_3.jpg" width="96" alt="Pilha de 3 pneus, prop low poly de borracha"> | **Pilha de 3 pneus**<br>[`tire_stack_3.glb`](models/tire_stack_3.glb) | borracha | 27 kg | sim, 3 pedaços (81 N·s) | sim | 432 | corrida, parque de apoio |
| <img src="previews/tire_stack_5_painted.jpg" width="96" alt="Pilha de 5 pneus pintados, prop low poly de borracha"> | **Pilha de 5 pneus pintados**<br>[`tire_stack_5_painted.glb`](models/tire_stack_5_painted.glb) | borracha | 45 kg | sim, 5 pedaços (135 N·s) | não | 720 | corrida |
| <img src="previews/old_tire.jpg" width="96" alt="Pneu velho, prop low poly de borracha"> | **Pneu velho**<br>[`old_tire.glb`](models/old_tire.glb) | borracha | 9,0 kg | não | sim | 144 | corrida, parque de apoio, cidade |
| <img src="previews/tire_barrier.jpg" width="96" alt="Barreira de pneus, prop low poly de borracha"> | **Barreira de pneus**<br>[`tire_barrier.glb`](models/tire_barrier.glb) | borracha | 70 kg | sim, 7 pedaços (245 N·s) | não | 876 | corrida |
| <img src="previews/marker_post_wood.jpg" width="96" alt="Madeira-guia, prop low poly de madeira"> | **Madeira-guia**<br>[`marker_post_wood.glb`](models/marker_post_wood.glb) | madeira | 6,0 kg | sim, 3 pedaços (21 N·s) | sim | 76 | corrida |
| <img src="previews/marker_post_painted.jpg" width="96" alt="Madeira-guia pintada, prop low poly de madeira"> | **Madeira-guia pintada**<br>[`marker_post_painted.glb`](models/marker_post_painted.glb) | madeira | 6,0 kg | sim, 2 pedaços (21 N·s) | sim | 68 | corrida, cidade |
| <img src="previews/snow_stake.jpg" width="96" alt="Estaca de neve, prop low poly de plástico"> | **Estaca de neve**<br>[`snow_stake.glb`](models/snow_stake.glb) | plástico | 2,0 kg | sim, 2 pedaços (12 N·s) | sim | 72 | corrida |
| <img src="previews/marker_post_red.jpg" width="96" alt="Baliza vermelha, prop low poly de madeira"> | **Baliza vermelha**<br>[`marker_post_red.glb`](models/marker_post_red.glb) | madeira | 4,0 kg | sim, 2 pedaços (14 N·s) | sim | 44 | corrida |
| <img src="previews/marker_post_white.jpg" width="96" alt="Baliza branca, prop low poly de madeira"> | **Baliza branca**<br>[`marker_post_white.glb`](models/marker_post_white.glb) | madeira | 4,0 kg | sim, 2 pedaços (14 N·s) | sim | 44 | corrida |
| <img src="previews/chevron_sign_left.jpg" width="96" alt="Placa de curva à esquerda, prop low poly de madeira"> | **Placa de curva à esquerda**<br>[`chevron_sign_left.glb`](models/chevron_sign_left.glb) | madeira | 18 kg | sim, 4 pedaços (54 N·s) | sim | 216 | corrida |
| <img src="previews/chevron_sign_right.jpg" width="96" alt="Placa de curva à direita, prop low poly de madeira"> | **Placa de curva à direita**<br>[`chevron_sign_right.glb`](models/chevron_sign_right.glb) | madeira | 18 kg | sim, 4 pedaços (54 N·s) | sim | 216 | corrida |
| <img src="previews/chevron_sign_wide.jpg" width="96" alt="Placa larga de curva, prop low poly de madeira"> | **Placa larga de curva**<br>[`chevron_sign_wide.glb`](models/chevron_sign_wide.glb) | madeira | 32 kg | sim, 5 pedaços (96 N·s) | sim | 280 | corrida |
| <img src="previews/kilometer_marker.jpg" width="96" alt="Marco de quilometragem, prop low poly de concreto"> | **Marco de quilometragem**<br>[`kilometer_marker.glb`](models/kilometer_marker.glb) | concreto | 90 kg | não | não | 108 | corrida, cidade |
| <img src="previews/kilometer_marker_wood.jpg" width="96" alt="Marco de madeira, prop low poly de madeira"> | **Marco de madeira**<br>[`kilometer_marker_wood.glb`](models/kilometer_marker_wood.glb) | madeira | 12 kg | sim, 2 pedaços (42 N·s) | sim | 100 | corrida |
| <img src="previews/warning_sign.jpg" width="96" alt="Placa de atenção, prop low poly de metal"> | **Placa de atenção**<br>[`warning_sign.glb`](models/warning_sign.glb) | metal | 12 kg | sim, 2 pedaços (120 N·s) | sim | 64 | corrida, cidade |
| <img src="previews/jump_warning_sign.jpg" width="96" alt="Placa de salto, prop low poly de metal"> | **Placa de salto**<br>[`jump_warning_sign.glb`](models/jump_warning_sign.glb) | metal | 12 kg | sim, 2 pedaços (120 N·s) | sim | 56 | corrida |
| <img src="previews/dangerous_curve_sign.jpg" width="96" alt="Placa de curva perigosa, prop low poly de metal"> | **Placa de curva perigosa**<br>[`dangerous_curve_sign.glb`](models/dangerous_curve_sign.glb) | metal | 12 kg | sim, 2 pedaços (120 N·s) | sim | 68 | corrida, cidade |
| <img src="previews/rustic_wooden_fence.jpg" width="96" alt="Cerca de madeira rústica, prop low poly de madeira"> | **Cerca de madeira rústica**<br>[`rustic_wooden_fence.glb`](models/rustic_wooden_fence.glb) | madeira | 40 kg | sim, 5 pedaços (120 N·s) | sim | 232 | corrida |
| <img src="previews/white_picket_fence.jpg" width="96" alt="Cerca de ripas branca, prop low poly de madeira"> | **Cerca de ripas branca**<br>[`white_picket_fence.glb`](models/white_picket_fence.glb) | madeira | 22 kg | sim, 7 pedaços (66 N·s) | sim | 240 | corrida, cidade |
| <img src="previews/hazard_tape_fence.jpg" width="96" alt="Cerca de fita zebrada, prop low poly de plástico"> | **Cerca de fita zebrada**<br>[`hazard_tape_fence.glb`](models/hazard_tape_fence.glb) | plástico | 2,0 kg | sim, 4 pedaços (5 N·s) | sim | 200 | corrida, parque de apoio, cidade |
| <img src="previews/plastic_mesh_fence.jpg" width="96" alt="Cerca de tela plástica, prop low poly de plástico"> | **Cerca de tela plástica**<br>[`plastic_mesh_fence.glb`](models/plastic_mesh_fence.glb) | plástico | 4,0 kg | sim, 2 pedaços (12 N·s) | sim | 208 | corrida, parque de apoio |
| <img src="previews/plastic_barrier_red.jpg" width="96" alt="Barreira plástica vermelha, prop low poly de plástico"> | **Barreira plástica vermelha**<br>[`plastic_barrier_red.glb`](models/plastic_barrier_red.glb) | plástico | 45 kg | não | não | 188 | corrida, parque de apoio, cidade |
| <img src="previews/plastic_barrier_white.jpg" width="96" alt="Barreira plástica branca, prop low poly de plástico"> | **Barreira plástica branca**<br>[`plastic_barrier_white.glb`](models/plastic_barrier_white.glb) | plástico | 45 kg | não | não | 188 | corrida, parque de apoio, cidade |
| <img src="previews/concrete_barrier.jpg" width="96" alt="Barreira de concreto, prop low poly de concreto"> | **Barreira de concreto**<br>[`concrete_barrier.glb`](models/concrete_barrier.glb) | concreto | 900 kg | não | não | 40 | corrida, cidade, parque de apoio |
| <img src="previews/metal_drum_blue.jpg" width="96" alt="Tambor de metal azul, prop low poly de metal"> | **Tambor de metal azul**<br>[`metal_drum_blue.glb`](models/metal_drum_blue.glb) | metal | 18 kg | não | sim | 264 | corrida, parque de apoio, cidade |
| <img src="previews/metal_drum_rusty.jpg" width="96" alt="Tambor enferrujado, prop low poly de metal"> | **Tambor enferrujado**<br>[`metal_drum_rusty.glb`](models/metal_drum_rusty.glb) | metal | 18 kg | não | sim | 264 | corrida, parque de apoio |
| <img src="previews/striped_signal_drum.jpg" width="96" alt="Tambor de sinalização, prop low poly de plástico"> | **Tambor de sinalização**<br>[`striped_signal_drum.glb`](models/striped_signal_drum.glb) | plástico | 9,0 kg | não | sim | 216 | corrida, cidade |
| <img src="previews/plastic_drum.jpg" width="96" alt="Bombona plástica, prop low poly de plástico"> | **Bombona plástica**<br>[`plastic_drum.glb`](models/plastic_drum.glb) | plástico | 12 kg | não | sim | 144 | corrida, parque de apoio |
| <img src="previews/wooden_box.jpg" width="96" alt="Caixa de madeira, prop low poly de madeira"> | **Caixa de madeira**<br>[`wooden_box.glb`](models/wooden_box.glb) | madeira | 14 kg | sim, 6 pedaços (42 N·s) | sim | 720 | corrida, parque de apoio, cidade |
| <img src="previews/wooden_crate_large.jpg" width="96" alt="Caixote grande de madeira, prop low poly de madeira"> | **Caixote grande de madeira**<br>[`wooden_crate_large.glb`](models/wooden_crate_large.glb) | madeira | 40 kg | sim, 6 pedaços (120 N·s) | sim | 940 | corrida, parque de apoio |
| <img src="previews/cardboard_box.jpg" width="96" alt="Caixa de papelão, prop low poly de papelão"> | **Caixa de papelão**<br>[`cardboard_box.glb`](models/cardboard_box.glb) | papelão | 2,0 kg | sim, 4 pedaços (5 N·s) | sim | 68 | corrida, parque de apoio, cidade |
| <img src="previews/cardboard_box_large.jpg" width="96" alt="Caixa de papelão grande, prop low poly de papelão"> | **Caixa de papelão grande**<br>[`cardboard_box_large.glb`](models/cardboard_box_large.glb) | papelão | 4,0 kg | sim, 4 pedaços (10 N·s) | sim | 68 | corrida, parque de apoio, cidade |
| <img src="previews/cardboard_box_stack.jpg" width="96" alt="Pilha de caixas de papelão, prop low poly de papelão"> | **Pilha de caixas de papelão**<br>[`cardboard_box_stack.glb`](models/cardboard_box_stack.glb) | papelão | 7,0 kg | sim, 3 pedaços (11 N·s) | sim | 168 | corrida, parque de apoio, cidade |
| <img src="previews/wooden_pallet.jpg" width="96" alt="Palete de madeira, prop low poly de madeira"> | **Palete de madeira**<br>[`wooden_pallet.glb`](models/wooden_pallet.glb) | madeira | 22 kg | sim, 6 pedaços (77 N·s) | sim | 376 | corrida, parque de apoio, cidade |
| <img src="previews/pallet_stack.jpg" width="96" alt="Pilha de paletes, prop low poly de madeira"> | **Pilha de paletes**<br>[`pallet_stack.glb`](models/pallet_stack.glb) | madeira | 88 kg | sim, 4 pedaços (176 N·s) | não | 1.408 | corrida, parque de apoio |
| <img src="previews/bush.jpg" width="96" alt="Arbusto, prop low poly de vegetal"> | **Arbusto**<br>[`bush.glb`](models/bush.glb) | vegetal | 6,0 kg | sim, 4 pedaços (18 N·s) | sim | 60 | corrida, cidade, concessionária |
| <img src="previews/flowering_bush.jpg" width="96" alt="Arbusto florido, prop low poly de vegetal"> | **Arbusto florido**<br>[`flowering_bush.glb`](models/flowering_bush.glb) | vegetal | 6,0 kg | sim, 4 pedaços (18 N·s) | sim | 200 | corrida, cidade, concessionária |
| <img src="previews/dry_bush.jpg" width="96" alt="Arbusto seco, prop low poly de vegetal"> | **Arbusto seco**<br>[`dry_bush.glb`](models/dry_bush.glb) | vegetal | 3,0 kg | sim, 4 pedaços (9 N·s) | sim | 132 | corrida |
| <img src="previews/sapling_leafy.jpg" width="96" alt="Arvoreta folhosa, prop low poly de vegetal"> | **Arvoreta folhosa**<br>[`sapling_leafy.glb`](models/sapling_leafy.glb) | vegetal | 35 kg | sim, 4 pedaços (77 N·s) | sim | 108 | corrida, cidade, concessionária |
| <img src="previews/sapling_pine.jpg" width="96" alt="Arvoreta pinheiro, prop low poly de vegetal"> | **Arvoreta pinheiro**<br>[`sapling_pine.glb`](models/sapling_pine.glb) | vegetal | 40 kg | sim, 4 pedaços (88 N·s) | sim | 132 | corrida |
| <img src="previews/sapling_dry.jpg" width="96" alt="Arvoreta seca, prop low poly de vegetal"> | **Arvoreta seca**<br>[`sapling_dry.glb`](models/sapling_dry.glb) | vegetal | 18 kg | sim, 4 pedaços (36 N·s) | sim | 108 | corrida |
| <img src="previews/staked_seedling.jpg" width="96" alt="Muda com estaca, prop low poly de vegetal"> | **Muda com estaca**<br>[`staked_seedling.glb`](models/staked_seedling.glb) | vegetal | 5,0 kg | sim, 2 pedaços (10 N·s) | sim | 68 | corrida, cidade, concessionária |
| <img src="previews/palm_tree_small.jpg" width="96" alt="Palmeira pequena, prop low poly de vegetal"> | **Palmeira pequena**<br>[`palm_tree_small.glb`](models/palm_tree_small.glb) | vegetal | 30 kg | sim, 5 pedaços (66 N·s) | sim | 124 | corrida, cidade, concessionária |
| <img src="previews/cactus.jpg" width="96" alt="Cacto, prop low poly de vegetal"> | **Cacto**<br>[`cactus.glb`](models/cactus.glb) | vegetal | 40 kg | sim, 3 pedaços (100 N·s) | sim | 188 | corrida |
| <img src="previews/log_small.jpg" width="96" alt="Tora pequena, prop low poly de madeira"> | **Tora pequena**<br>[`log_small.glb`](models/log_small.glb) | madeira | 110 kg | não | não | 80 | corrida |
| <img src="previews/log_large.jpg" width="96" alt="Tora grande, prop low poly de madeira"> | **Tora grande**<br>[`log_large.glb`](models/log_large.glb) | madeira | 600 kg | não | não | 100 | corrida |
| <img src="previews/log_pile.jpg" width="96" alt="Pilha de toras, prop low poly de madeira"> | **Pilha de toras**<br>[`log_pile.glb`](models/log_pile.glb) | madeira | 1.200 kg | sim, 6 pedaços (4.800 N·s) | não | 528 | corrida |
| <img src="previews/tree_stump.jpg" width="96" alt="Toco de árvore, prop low poly de madeira"> | **Toco de árvore**<br>[`tree_stump.glb`](models/tree_stump.glb) | madeira | 220 kg | não | não | 160 | corrida |
| <img src="previews/rock_small.jpg" width="96" alt="Pedra pequena, prop low poly de pedra"> | **Pedra pequena**<br>[`rock_small.glb`](models/rock_small.glb) | pedra | 45 kg | não | não | 20 | corrida, cidade |
| <img src="previews/rock_medium.jpg" width="96" alt="Pedra média, prop low poly de pedra"> | **Pedra média**<br>[`rock_medium.glb`](models/rock_medium.glb) | pedra | 320 kg | não | não | 40 | corrida |
| <img src="previews/stone_slab.jpg" width="96" alt="Laje de pedra, prop low poly de pedra"> | **Laje de pedra**<br>[`stone_slab.glb`](models/stone_slab.glb) | pedra | 500 kg | não | não | 20 | corrida, concessionária |
| <img src="previews/rock_pile.jpg" width="96" alt="Monte de pedras, prop low poly de pedra"> | **Monte de pedras**<br>[`rock_pile.glb`](models/rock_pile.glb) | pedra | 80 kg | sim, 4 pedaços (160 N·s) | não | 80 | corrida |
| <img src="previews/milk_churn.jpg" width="96" alt="Latão de leite, prop low poly de metal"> | **Latão de leite**<br>[`milk_churn.glb`](models/milk_churn.glb) | metal | 9,0 kg | não | sim | 164 | corrida, parque de apoio |
| <img src="previews/marker_flag.jpg" width="96" alt="Bandeira de marcação, prop low poly de plástico"> | **Bandeira de marcação**<br>[`marker_flag.glb`](models/marker_flag.glb) | plástico | 1,2 kg | sim, 2 pedaços (4 N·s) | sim | 28 | corrida |
| <img src="previews/checkered_flag.jpg" width="96" alt="Bandeira quadriculada, prop low poly de tecido"> | **Bandeira quadriculada**<br>[`checkered_flag.glb`](models/checkered_flag.glb) | tecido | 1,5 kg | sim, 2 pedaços (5 N·s) | sim | 164 | corrida, parque de apoio |
| <img src="previews/pennant_bunting.jpg" width="96" alt="Fileira de bandeirolas, prop low poly de tecido"> | **Fileira de bandeirolas**<br>[`pennant_bunting.glb`](models/pennant_bunting.glb) | tecido | 3,0 kg | sim, 5 pedaços (8 N·s) | sim | 116 | corrida, parque de apoio, cidade |
| <img src="previews/countdown_sign_3_bars.jpg" width="96" alt="Placa de contagem (3 faixas), prop low poly de madeira"> | **Placa de contagem (3 faixas)**<br>[`countdown_sign_3_bars.glb`](models/countdown_sign_3_bars.glb) | madeira | 9,0 kg | sim, 2 pedaços (27 N·s) | sim | 124 | corrida |
| <img src="previews/countdown_sign_2_bars.jpg" width="96" alt="Placa de contagem (2 faixas), prop low poly de madeira"> | **Placa de contagem (2 faixas)**<br>[`countdown_sign_2_bars.glb`](models/countdown_sign_2_bars.glb) | madeira | 9,0 kg | sim, 2 pedaços (27 N·s) | sim | 112 | corrida |
| <img src="previews/countdown_sign_1_bar.jpg" width="96" alt="Placa de contagem (1 faixa), prop low poly de madeira"> | **Placa de contagem (1 faixa)**<br>[`countdown_sign_1_bar.glb`](models/countdown_sign_1_bar.glb) | madeira | 9,0 kg | sim, 2 pedaços (27 N·s) | sim | 100 | corrida |
| <img src="previews/scarecrow.jpg" width="96" alt="Espantalho, prop low poly de tecido"> | **Espantalho**<br>[`scarecrow.glb`](models/scarecrow.glb) | tecido | 12 kg | sim, 3 pedaços (30 N·s) | sim | 204 | corrida |
| <img src="previews/wheelbarrow.jpg" width="96" alt="Carrinho de mão, prop low poly de metal"> | **Carrinho de mão**<br>[`wheelbarrow.glb`](models/wheelbarrow.glb) | metal | 18 kg | não | sim | 256 | corrida, parque de apoio, cidade |
| <img src="previews/striped_sawhorse.jpg" width="96" alt="Cavalete listrado, prop low poly de madeira"> | **Cavalete listrado**<br>[`striped_sawhorse.glb`](models/striped_sawhorse.glb) | madeira | 10 kg | sim, 3 pedaços (30 N·s) | sim | 172 | corrida, cidade, parque de apoio |
| <img src="previews/roadworks_sawhorse.jpg" width="96" alt="Cavalete de obra, prop low poly de plástico"> | **Cavalete de obra**<br>[`roadworks_sawhorse.glb`](models/roadworks_sawhorse.glb) | plástico | 7,0 kg | sim, 4 pedaços (21 N·s) | sim | 192 | corrida, cidade |
| <img src="previews/sandbag.jpg" width="96" alt="Saco de areia, prop low poly de tecido"> | **Saco de areia**<br>[`sandbag.glb`](models/sandbag.glb) | tecido | 25 kg | não | sim | 88 | corrida, parque de apoio |
| <img src="previews/sandbag_wall.jpg" width="96" alt="Muro de sacos de areia, prop low poly de tecido"> | **Muro de sacos de areia**<br>[`sandbag_wall.glb`](models/sandbag_wall.glb) | tecido | 150 kg | sim, 6 pedaços (300 N·s) | não | 264 | corrida, parque de apoio |
| <img src="previews/light_tower.jpg" width="96" alt="Torre de iluminação, prop low poly de metal"> | **Torre de iluminação**<br>[`light_tower.glb`](models/light_tower.glb) | metal | 450 kg | não | não | 728 | corrida, parque de apoio |
| <img src="previews/timing_totem.jpg" width="96" alt="Totem de cronometragem, prop low poly de metal"> | **Totem de cronometragem**<br>[`timing_totem.glb`](models/timing_totem.glb) | metal | 18 kg | sim, 2 pedaços (108 N·s) | sim | 160 | corrida, parque de apoio |
| <img src="previews/checkpoint_sign.jpg" width="96" alt="Placa de posto de controle, prop low poly de madeira"> | **Placa de posto de controle**<br>[`checkpoint_sign.glb`](models/checkpoint_sign.glb) | madeira | 14 kg | sim, 3 pedaços (42 N·s) | sim | 140 | corrida, parque de apoio |
| <img src="previews/steel_guard_rail.jpg" width="96" alt="Defensa metálica, prop low poly de metal"> | **Defensa metálica**<br>[`steel_guard_rail.glb`](models/steel_guard_rail.glb) | metal | 600 kg | sim, 3 pedaços (4.200 N·s) | não | 140 | corrida, cidade |
| <img src="previews/steel_guard_rail_end.jpg" width="96" alt="Ponta de defensa metálica, prop low poly de metal"> | **Ponta de defensa metálica**<br>[`steel_guard_rail_end.glb`](models/steel_guard_rail_end.glb) | metal | 200 kg | sim, 3 pedaços (1.400 N·s) | não | 220 | corrida, cidade |
| <img src="previews/arrow_board_trailer.jpg" width="96" alt="Carreta com painel de seta luminosa, prop low poly de metal"> | **Carreta com painel de seta luminosa**<br>[`arrow_board_trailer.glb`](models/arrow_board_trailer.glb) | metal | 350 kg | sim, 2 pedaços (2.800 N·s) | não | 350 | corrida, cidade, parque de apoio |
| <img src="previews/roadworks_detour_sign.jpg" width="96" alt="Placa de desvio de obra, prop low poly de metal"> | **Placa de desvio de obra**<br>[`roadworks_detour_sign.glb`](models/roadworks_detour_sign.glb) | metal | 14 kg | sim, 2 pedaços (140 N·s) | sim | 128 | corrida, cidade |
| <img src="previews/railroad_crossbuck.jpg" width="96" alt="Cruz de passagem de nível, prop low poly de metal"> | **Cruz de passagem de nível**<br>[`railroad_crossbuck.glb`](models/railroad_crossbuck.glb) | metal | 15 kg | sim, 2 pedaços (150 N·s) | sim | 72 | corrida, cidade |
| <img src="previews/train_crossing_sign.jpg" width="96" alt="Placa de cruzamento com trem, prop low poly de metal"> | **Placa de cruzamento com trem**<br>[`train_crossing_sign.glb`](models/train_crossing_sign.glb) | metal | 12 kg | sim, 2 pedaços (120 N·s) | sim | 172 | corrida, cidade |
| <img src="previews/steep_descent_sign.jpg" width="96" alt="Placa de descida íngreme, prop low poly de metal"> | **Placa de descida íngreme**<br>[`steep_descent_sign.glb`](models/steep_descent_sign.glb) | metal | 12 kg | sim, 2 pedaços (120 N·s) | sim | 60 | corrida, cidade |
| <img src="previews/narrow_road_sign.jpg" width="96" alt="Placa de pista estreita, prop low poly de metal"> | **Placa de pista estreita**<br>[`narrow_road_sign.glb`](models/narrow_road_sign.glb) | metal | 12 kg | sim, 2 pedaços (120 N·s) | sim | 96 | corrida, cidade |
| <img src="previews/slippery_road_sign.jpg" width="96" alt="Placa de pista escorregadia, prop low poly de metal"> | **Placa de pista escorregadia**<br>[`slippery_road_sign.glb`](models/slippery_road_sign.glb) | metal | 12 kg | sim, 2 pedaços (120 N·s) | sim | 136 | corrida, cidade |
| <img src="previews/tumbleweed.jpg" width="96" alt="Rolo de capim seco, prop low poly de vegetal"> | **Rolo de capim seco**<br>[`tumbleweed.glb`](models/tumbleweed.glb) | vegetal | 1,5 kg | não | sim | 356 | corrida |
| <img src="previews/fern_large.jpg" width="96" alt="Samambaia grande, prop low poly de vegetal"> | **Samambaia grande**<br>[`fern_large.glb`](models/fern_large.glb) | vegetal | 5,0 kg | sim, 4 pedaços (15 N·s) | sim | 178 | corrida, cidade, concessionária |
| <img src="previews/broadleaf_clump.jpg" width="96" alt="Touceira de folhas largas, prop low poly de vegetal"> | **Touceira de folhas largas**<br>[`broadleaf_clump.glb`](models/broadleaf_clump.glb) | vegetal | 8,0 kg | sim, 4 pedaços (24 N·s) | sim | 182 | corrida, cidade, concessionária |
| <img src="previews/trimmed_hedge.jpg" width="96" alt="Cerca viva aparada, prop low poly de vegetal"> | **Cerca viva aparada**<br>[`trimmed_hedge.glb`](models/trimmed_hedge.glb) | vegetal | 60 kg | sim, 3 pedaços (150 N·s) | não | 244 | corrida, cidade |
| <img src="previews/telegraph_pole.jpg" width="96" alt="Poste de telégrafo, prop low poly de madeira"> | **Poste de telégrafo**<br>[`telegraph_pole.glb`](models/telegraph_pole.glb) | madeira | 400 kg | não | não | 448 | corrida |
| <img src="previews/jump_ramp.jpg" width="96" alt="Rampa de salto, prop low poly de madeira"> | **Rampa de salto**<br>[`jump_ramp.glb`](models/jump_ramp.glb) | madeira | 260 kg | sim, 7 pedaços (1.300 N·s) | não | 372 | corrida |
| <img src="previews/podium_three_step.jpg" width="96" alt="Pódio de três degraus, prop low poly de madeira"> | **Pódio de três degraus**<br>[`podium_three_step.glb`](models/podium_three_step.glb) | madeira | 220 kg | não | não | 440 | corrida, parque de apoio, cidade |
| <img src="previews/inflatable_start_arch.jpg" width="96" alt="Arco inflável de largada, prop low poly de tecido"> | **Arco inflável de largada**<br>[`inflatable_start_arch.glb`](models/inflatable_start_arch.glb) | tecido | 70 kg | não | não | 472 | corrida, parque de apoio |
| <img src="previews/timing_table_parasol.jpg" width="96" alt="Mesa de cronometragem com guarda-sol, prop low poly de plástico"> | **Mesa de cronometragem com guarda-sol**<br>[`timing_table_parasol.glb`](models/timing_table_parasol.glb) | plástico | 30 kg | sim, 4 pedaços (180 N·s) | sim | 416 | corrida, parque de apoio |
| <img src="previews/windsock.jpg" width="96" alt="Biruta no mastro, prop low poly de tecido"> | **Biruta no mastro**<br>[`windsock.glb`](models/windsock.glb) | tecido | 60 kg | não | não | 256 | corrida, parque de apoio |
| <img src="previews/pa_speaker_tripod.jpg" width="96" alt="Caixa de som no tripé, prop low poly de plástico"> | **Caixa de som no tripé**<br>[`pa_speaker_tripod.glb`](models/pa_speaker_tripod.glb) | plástico | 19 kg | não | sim | 296 | corrida, parque de apoio, cidade |

## Parque de apoio

Ferramentas, macacos, compressor, gerador, cadeiras, mesas dobráveis, garrafões, caixas térmicas, rodas, peças de carroceria, tendas e estantes do parque de serviço da equipe. 26 props.

![Parque de apoio: 26 props](docs/service-park.jpg)

| Prévia | Prop | Material | Massa | Quebra | Voa | Triângulos | Onde serve |
|---|---|---|---|---|---|---|---|
| <img src="previews/toolbox.jpg" width="96" alt="Caixa de ferramentas, prop low poly de metal"> | **Caixa de ferramentas**<br>[`toolbox.glb`](models/toolbox.glb) | metal | 12 kg | não | sim | 136 | parque de apoio, corrida |
| <img src="previews/tool_cart.jpg" width="96" alt="Carrinho de ferramentas, prop low poly de metal"> | **Carrinho de ferramentas**<br>[`tool_cart.glb`](models/tool_cart.glb) | metal | 70 kg | não | não | 372 | parque de apoio |
| <img src="previews/hydraulic_floor_jack.jpg" width="96" alt="Macaco hidráulico, prop low poly de metal"> | **Macaco hidráulico**<br>[`hydraulic_floor_jack.glb`](models/hydraulic_floor_jack.glb) | metal | 32 kg | não | sim | 256 | parque de apoio |
| <img src="previews/jack_stand.jpg" width="96" alt="Cavalete de mecânico, prop low poly de metal"> | **Cavalete de mecânico**<br>[`jack_stand.glb`](models/jack_stand.glb) | metal | 6,0 kg | não | sim | 84 | parque de apoio |
| <img src="previews/air_compressor.jpg" width="96" alt="Compressor de ar, prop low poly de metal"> | **Compressor de ar**<br>[`air_compressor.glb`](models/air_compressor.glb) | metal | 45 kg | não | não | 376 | parque de apoio, cidade |
| <img src="previews/portable_generator.jpg" width="96" alt="Gerador portátil, prop low poly de metal"> | **Gerador portátil**<br>[`portable_generator.glb`](models/portable_generator.glb) | metal | 85 kg | não | não | 252 | parque de apoio, corrida |
| <img src="previews/folding_chair.jpg" width="96" alt="Cadeira dobrável, prop low poly de metal"> | **Cadeira dobrável**<br>[`folding_chair.glb`](models/folding_chair.glb) | metal | 4,0 kg | não | sim | 88 | parque de apoio, corrida, cidade |
| <img src="previews/plastic_chair.jpg" width="96" alt="Cadeira de plástico, prop low poly de plástico"> | **Cadeira de plástico**<br>[`plastic_chair.glb`](models/plastic_chair.glb) | plástico | 3,0 kg | não | sim | 204 | parque de apoio, cidade, corrida |
| <img src="previews/folding_table.jpg" width="96" alt="Mesa dobrável, prop low poly de plástico"> | **Mesa dobrável**<br>[`folding_table.glb`](models/folding_table.glb) | plástico | 14 kg | não | sim | 156 | parque de apoio, corrida, cidade |
| <img src="previews/water_jug.jpg" width="96" alt="Garrafão de água, prop low poly de plástico"> | **Garrafão de água**<br>[`water_jug.glb`](models/water_jug.glb) | plástico | 20 kg | não | sim | 204 | parque de apoio, cidade, concessionária |
| <img src="previews/fuel_can.jpg" width="96" alt="Galão de combustível, prop low poly de metal"> | **Galão de combustível**<br>[`fuel_can.glb`](models/fuel_can.glb) | metal | 5,0 kg | não | sim | 100 | parque de apoio, corrida |
| <img src="previews/cooler_box.jpg" width="96" alt="Caixa térmica, prop low poly de plástico"> | **Caixa térmica**<br>[`cooler_box.glb`](models/cooler_box.glb) | plástico | 7,0 kg | não | sim | 112 | parque de apoio, cidade, corrida |
| <img src="previews/rally_wheel.jpg" width="96" alt="Roda de rali, prop low poly de borracha"> | **Roda de rali**<br>[`rally_wheel.glb`](models/rally_wheel.glb) | borracha | 18 kg | não | sim | 192 | parque de apoio, concessionária, corrida |
| <img src="previews/wheel_stack.jpg" width="96" alt="Pilha de rodas, prop low poly de borracha"> | **Pilha de rodas**<br>[`wheel_stack.glb`](models/wheel_stack.glb) | borracha | 72 kg | sim, 4 pedaços (216 N·s) | não | 768 | parque de apoio, corrida |
| <img src="previews/spare_bumper.jpg" width="96" alt="Para-choque reserva, prop low poly de plástico"> | **Para-choque reserva**<br>[`spare_bumper.glb`](models/spare_bumper.glb) | plástico | 6,0 kg | não | sim | 392 | parque de apoio |
| <img src="previews/spare_hood.jpg" width="96" alt="Capô reserva, prop low poly de metal"> | **Capô reserva**<br>[`spare_hood.glb`](models/spare_hood.glb) | metal | 12 kg | não | sim | 112 | parque de apoio |
| <img src="previews/folding_canopy_tent.jpg" width="96" alt="Tenda dobrável, prop low poly de tecido"> | **Tenda dobrável**<br>[`folding_canopy_tent.glb`](models/folding_canopy_tent.glb) | tecido | 30 kg | sim, 5 pedaços (180 N·s) | sim | 72 | parque de apoio, corrida, cidade |
| <img src="previews/fire_extinguisher.jpg" width="96" alt="Extintor, prop low poly de metal"> | **Extintor**<br>[`fire_extinguisher.glb`](models/fire_extinguisher.glb) | metal | 9,0 kg | não | sim | 108 | parque de apoio, concessionária, cidade |
| <img src="previews/bucket.jpg" width="96" alt="Balde, prop low poly de plástico"> | **Balde**<br>[`bucket.glb`](models/bucket.glb) | plástico | 1,0 kg | não | sim | 112 | parque de apoio, cidade, corrida |
| <img src="previews/workbench.jpg" width="96" alt="Bancada de trabalho, prop low poly de madeira"> | **Bancada de trabalho**<br>[`workbench.glb`](models/workbench.glb) | madeira | 45 kg | não | não | 192 | parque de apoio |
| <img src="previews/parts_shelf.jpg" width="96" alt="Estante de peças, prop low poly de metal"> | **Estante de peças**<br>[`parts_shelf.glb`](models/parts_shelf.glb) | metal | 40 kg | não | sim | 316 | parque de apoio |
| <img src="previews/plastic_parts_bin.jpg" width="96" alt="Caixa plástica de peças, prop low poly de plástico"> | **Caixa plástica de peças**<br>[`plastic_parts_bin.glb`](models/plastic_parts_bin.glb) | plástico | 3,0 kg | não | sim | 92 | parque de apoio, cidade |
| <img src="previews/coiled_hose.jpg" width="96" alt="Mangueira enrolada, prop low poly de plástico"> | **Mangueira enrolada**<br>[`coiled_hose.glb`](models/coiled_hose.glb) | plástico | 8,0 kg | não | sim | 184 | parque de apoio, cidade |
| <img src="previews/feather_flag.jpg" width="96" alt="Bandeira vela, prop low poly de tecido"> | **Bandeira vela**<br>[`feather_flag.glb`](models/feather_flag.glb) | tecido | 3,0 kg | não | sim | 120 | parque de apoio, concessionária, corrida |
| <img src="previews/service_park_board.jpg" width="96" alt="Painel do parque de apoio, prop low poly de madeira"> | **Painel do parque de apoio**<br>[`service_park_board.glb`](models/service_park_board.glb) | madeira | 16 kg | sim, 4 pedaços (48 N·s) | sim | 116 | parque de apoio, corrida |
| <img src="previews/tire_rack.jpg" width="96" alt="Rack de pneus, prop low poly de metal"> | **Rack de pneus**<br>[`tire_rack.glb`](models/tire_rack.glb) | metal | 60 kg | não | não | 624 | parque de apoio, concessionária |

## Concessionária

Vasos, sofás, poltronas, balcões, totens, expositores de rodas e pneus, plataforma giratória e móveis de escritório para a loja de carros. 17 props.

![Concessionária: 17 props](docs/car-dealership.jpg)

| Prévia | Prop | Material | Massa | Quebra | Voa | Triângulos | Onde serve |
|---|---|---|---|---|---|---|---|
| <img src="previews/potted_plant.jpg" width="96" alt="Vaso com planta, prop low poly de concreto"> | **Vaso com planta**<br>[`potted_plant.glb`](models/potted_plant.glb) | concreto | 25 kg | não | sim | 100 | concessionária, cidade |
| <img src="previews/tall_planter_grass.jpg" width="96" alt="Vaso alto com capim, prop low poly de concreto"> | **Vaso alto com capim**<br>[`tall_planter_grass.glb`](models/tall_planter_grass.glb) | concreto | 40 kg | não | sim | 120 | concessionária, cidade |
| <img src="previews/potted_palm.jpg" width="96" alt="Palmeira em vaso, prop low poly de vegetal"> | **Palmeira em vaso**<br>[`potted_palm.glb`](models/potted_palm.glb) | vegetal | 30 kg | não | sim | 80 | concessionária |
| <img src="previews/sofa_two_seat.jpg" width="96" alt="Sofá de dois lugares, prop low poly de tecido"> | **Sofá de dois lugares**<br>[`sofa_two_seat.glb`](models/sofa_two_seat.glb) | tecido | 45 kg | não | não | 344 | concessionária |
| <img src="previews/armchair.jpg" width="96" alt="Poltrona, prop low poly de tecido"> | **Poltrona**<br>[`armchair.glb`](models/armchair.glb) | tecido | 25 kg | não | sim | 220 | concessionária |
| <img src="previews/glass_coffee_table.jpg" width="96" alt="Mesa de centro de vidro, prop low poly de vidro"> | **Mesa de centro de vidro**<br>[`glass_coffee_table.glb`](models/glass_coffee_table.glb) | vidro | 25 kg | sim, 4 pedaços (50 N·s) | sim | 72 | concessionária |
| <img src="previews/reception_desk.jpg" width="96" alt="Balcão de recepção, prop low poly de madeira"> | **Balcão de recepção**<br>[`reception_desk.glb`](models/reception_desk.glb) | madeira | 140 kg | não | não | 136 | concessionária |
| <img src="previews/information_totem.jpg" width="96" alt="Totem informativo, prop low poly de metal"> | **Totem informativo**<br>[`information_totem.glb`](models/information_totem.glb) | metal | 40 kg | não | sim | 124 | concessionária, cidade |
| <img src="previews/wheel_display_stand.jpg" width="96" alt="Expositor de rodas, prop low poly de metal"> | **Expositor de rodas**<br>[`wheel_display_stand.glb`](models/wheel_display_stand.glb) | metal | 35 kg | não | sim | 664 | concessionária, parque de apoio |
| <img src="previews/tire_display_tower.jpg" width="96" alt="Torre de pneus, prop low poly de borracha"> | **Torre de pneus**<br>[`tire_display_tower.glb`](models/tire_display_tower.glb) | borracha | 60 kg | não | não | 672 | concessionária, parque de apoio |
| <img src="previews/office_chair.jpg" width="96" alt="Cadeira de escritório, prop low poly de plástico"> | **Cadeira de escritório**<br>[`office_chair.glb`](models/office_chair.glb) | plástico | 12 kg | não | sim | 292 | concessionária |
| <img src="previews/sales_desk.jpg" width="96" alt="Mesa de vendedor, prop low poly de madeira"> | **Mesa de vendedor**<br>[`sales_desk.glb`](models/sales_desk.glb) | madeira | 50 kg | não | não | 116 | concessionária |
| <img src="previews/bar_stool.jpg" width="96" alt="Banqueta alta, prop low poly de metal"> | **Banqueta alta**<br>[`bar_stool.glb`](models/bar_stool.glb) | metal | 5,0 kg | não | sim | 124 | concessionária, cidade |
| <img src="previews/floor_lamp.jpg" width="96" alt="Luminária de chão, prop low poly de metal"> | **Luminária de chão**<br>[`floor_lamp.glb`](models/floor_lamp.glb) | metal | 6,0 kg | não | sim | 140 | concessionária |
| <img src="previews/glass_partition.jpg" width="96" alt="Divisória de vidro, prop low poly de vidro"> | **Divisória de vidro**<br>[`glass_partition.glb`](models/glass_partition.glb) | vidro | 30 kg | sim, 6 pedaços (60 N·s) | sim | 60 | concessionária, cidade |
| <img src="previews/car_turntable.jpg" width="96" alt="Plataforma giratória, prop low poly de metal"> | **Plataforma giratória**<br>[`car_turntable.glb`](models/car_turntable.glb) | metal | 400 kg | não | não | 336 | concessionária |
| <img src="previews/rope_stanchion.jpg" width="96" alt="Pedestal com cordão, prop low poly de metal"> | **Pedestal com cordão**<br>[`rope_stanchion.glb`](models/rope_stanchion.glb) | metal | 9,0 kg | sim, 3 pedaços (36 N·s) | sim | 328 | concessionária |

## Cidade e vila

Bancos, postes, lixeiras, hidrantes, bancas, placas de trânsito sem texto, ponto de ônibus, semáforo e o que mais enfeita a rua de uma cidade, mais a vila do interior: carrinho de pipoca, poço com sarilho, carro de boi e varal de roupas. 28 props.

![Cidade e vila: 28 props](docs/town-and-village.jpg)

| Prévia | Prop | Material | Massa | Quebra | Voa | Triângulos | Onde serve |
|---|---|---|---|---|---|---|---|
| <img src="previews/park_bench.jpg" width="96" alt="Banco de praça, prop low poly de madeira"> | **Banco de praça**<br>[`park_bench.glb`](models/park_bench.glb) | madeira | 40 kg | sim, 6 pedaços (160 N·s) | sim | 328 | cidade, concessionária, parque de apoio |
| <img src="previews/street_lamp.jpg" width="96" alt="Poste de luz, prop low poly de metal"> | **Poste de luz**<br>[`street_lamp.glb`](models/street_lamp.glb) | metal | 220 kg | não | não | 144 | cidade, concessionária |
| <img src="previews/street_trash_bin.jpg" width="96" alt="Lixeira de rua, prop low poly de metal"> | **Lixeira de rua**<br>[`street_trash_bin.glb`](models/street_trash_bin.glb) | metal | 15 kg | não | sim | 222 | cidade, concessionária, parque de apoio |
| <img src="previews/wheeled_trash_container.jpg" width="96" alt="Contêiner de lixo com rodas, prop low poly de plástico"> | **Contêiner de lixo com rodas**<br>[`wheeled_trash_container.glb`](models/wheeled_trash_container.glb) | plástico | 14 kg | não | sim | 136 | cidade, parque de apoio |
| <img src="previews/fire_hydrant.jpg" width="96" alt="Hidrante, prop low poly de metal"> | **Hidrante**<br>[`fire_hydrant.glb`](models/fire_hydrant.glb) | metal | 90 kg | não | não | 268 | cidade |
| <img src="previews/magazine_stand.jpg" width="96" alt="Banca de revistas, prop low poly de metal"> | **Banca de revistas**<br>[`magazine_stand.glb`](models/magazine_stand.glb) | metal | 380 kg | não | não | 400 | cidade |
| <img src="previews/octagonal_stop_sign.jpg" width="96" alt="Placa octogonal de parada, prop low poly de metal"> | **Placa octogonal de parada**<br>[`octagonal_stop_sign.glb`](models/octagonal_stop_sign.glb) | metal | 10 kg | sim, 2 pedaços (100 N·s) | sim | 92 | cidade, corrida |
| <img src="previews/direction_arrow_sign.jpg" width="96" alt="Placa de direção, prop low poly de metal"> | **Placa de direção**<br>[`direction_arrow_sign.glb`](models/direction_arrow_sign.glb) | metal | 10 kg | sim, 2 pedaços (100 N·s) | sim | 60 | cidade, corrida |
| <img src="previews/round_prohibition_sign.jpg" width="96" alt="Placa circular de proibição, prop low poly de metal"> | **Placa circular de proibição**<br>[`round_prohibition_sign.glb`](models/round_prohibition_sign.glb) | metal | 10 kg | sim, 2 pedaços (100 N·s) | sim | 148 | cidade |
| <img src="previews/traffic_light.jpg" width="96" alt="Semáforo, prop low poly de metal"> | **Semáforo**<br>[`traffic_light.glb`](models/traffic_light.glb) | metal | 130 kg | não | não | 256 | cidade |
| <img src="previews/bollard.jpg" width="96" alt="Pilarete, prop low poly de concreto"> | **Pilarete**<br>[`bollard.glb`](models/bollard.glb) | concreto | 60 kg | não | não | 80 | cidade, concessionária |
| <img src="previews/concrete_planter.jpg" width="96" alt="Floreira de concreto, prop low poly de concreto"> | **Floreira de concreto**<br>[`concrete_planter.glb`](models/concrete_planter.glb) | concreto | 420 kg | não | não | 116 | cidade, concessionária |
| <img src="previews/mailbox.jpg" width="96" alt="Caixa de correio, prop low poly de metal"> | **Caixa de correio**<br>[`mailbox.glb`](models/mailbox.glb) | metal | 15 kg | sim, 2 pedaços (120 N·s) | sim | 120 | cidade |
| <img src="previews/bus_shelter.jpg" width="96" alt="Abrigo de ponto, prop low poly de metal"> | **Abrigo de ponto**<br>[`bus_shelter.glb`](models/bus_shelter.glb) | metal | 320 kg | não | não | 152 | cidade |
| <img src="previews/bike_rack.jpg" width="96" alt="Bicicletário, prop low poly de metal"> | **Bicicletário**<br>[`bike_rack.glb`](models/bike_rack.glb) | metal | 30 kg | não | sim | 252 | cidade, concessionária |
| <img src="previews/construction_fence_panel.jpg" width="96" alt="Grade de obra, prop low poly de metal"> | **Grade de obra**<br>[`construction_fence_panel.glb`](models/construction_fence_panel.glb) | metal | 18 kg | não | sim | 316 | cidade, parque de apoio, corrida |
| <img src="previews/phone_booth.jpg" width="96" alt="Cabine de telefone, prop low poly de plástico"> | **Cabine de telefone**<br>[`phone_booth.glb`](models/phone_booth.glb) | plástico | 50 kg | não | não | 224 | cidade |
| <img src="previews/shopping_cart.jpg" width="96" alt="Carrinho de compras, prop low poly de metal"> | **Carrinho de compras**<br>[`shopping_cart.glb`](models/shopping_cart.glb) | metal | 14 kg | não | sim | 324 | cidade |
| <img src="previews/parking_meter.jpg" width="96" alt="Parquímetro, prop low poly de metal"> | **Parquímetro**<br>[`parking_meter.glb`](models/parking_meter.glb) | metal | 25 kg | não | sim | 92 | cidade |
| <img src="previews/market_crate_fruit.jpg" width="96" alt="Caixote de feira com frutas, prop low poly de madeira"> | **Caixote de feira com frutas**<br>[`market_crate_fruit.glb`](models/market_crate_fruit.glb) | madeira | 9,0 kg | sim, 5 pedaços (27 N·s) | sim | 652 | cidade, corrida |
| <img src="previews/wooden_barrel.jpg" width="96" alt="Barril de madeira, prop low poly de madeira"> | **Barril de madeira**<br>[`wooden_barrel.glb`](models/wooden_barrel.glb) | madeira | 50 kg | sim, 4 pedaços (250 N·s) | não | 216 | cidade, corrida, parque de apoio |
| <img src="previews/bottle_crate.jpg" width="96" alt="Engradado de garrafas, prop low poly de vidro"> | **Engradado de garrafas**<br>[`bottle_crate.glb`](models/bottle_crate.glb) | vidro | 14 kg | sim, 4 pedaços (42 N·s) | sim | 620 | cidade, parque de apoio |
| <img src="previews/glass_panel_stand.jpg" width="96" alt="Painel de vidro no cavalete, prop low poly de vidro"> | **Painel de vidro no cavalete**<br>[`glass_panel_stand.glb`](models/glass_panel_stand.glb) | vidro | 22 kg | sim, 4 pedaços (44 N·s) | sim | 88 | cidade, parque de apoio |
| <img src="previews/ceramic_pot.jpg" width="96" alt="Vaso de cerâmica, prop low poly de concreto"> | **Vaso de cerâmica**<br>[`ceramic_pot.glb`](models/ceramic_pot.glb) | concreto | 18 kg | sim, 4 pedaços (54 N·s) | sim | 120 | cidade, concessionária |
| <img src="previews/popcorn_cart.jpg" width="96" alt="Carrinho de pipoca, prop low poly de metal"> | **Carrinho de pipoca**<br>[`popcorn_cart.glb`](models/popcorn_cart.glb) | metal | 85 kg | não | não | 1.076 | cidade, parque de apoio |
| <img src="previews/village_well_windlass.jpg" width="96" alt="Poço com sarilho, prop low poly de pedra"> | **Poço com sarilho**<br>[`village_well_windlass.glb`](models/village_well_windlass.glb) | pedra | 950 kg | não | não | 700 | cidade |
| <img src="previews/ox_cart.jpg" width="96" alt="Carro de boi, prop low poly de madeira"> | **Carro de boi**<br>[`ox_cart.glb`](models/ox_cart.glb) | madeira | 450 kg | sim, 4 pedaços (2.250 N·s) | não | 864 | cidade, corrida |
| <img src="previews/clothesline_laundry.jpg" width="96" alt="Varal de roupas, prop low poly de tecido"> | **Varal de roupas**<br>[`clothesline_laundry.glb`](models/clothesline_laundry.glb) | tecido | 14 kg | sim, 6 pedaços (42 N·s) | sim | 464 | cidade |

## Pastas

- `models/<id>.glb`: o prop pronto para uso em tempo real, com o objeto `Whole` e, nos quebráveis, os pedaços `Piece_NN`.
- `textures/prop_<material>.png`: as texturas de 64×64 px de cada material (as mesmas que vão dentro dos `.glb`).
- `previews/<id>.jpg`: uma vista três-quartos de cada prop.
- `catalog.json`: todos os props com nome (inglês e português), seção, descrição, material, massa, resistência, pedaços, colisor, medidas, triângulos e os caminhos dos arquivos.
- `docs/`: o mosaico com todos os props (`all-props.jpg`) e um mosaico por seção.
- `llms.txt`: a lista dos props em texto simples, para ferramentas de busca e assistentes.

## Como usar os modelos

- Metros, eixo Y para cima. A frente do prop aponta para +Z. A origem fica no chão, no centro da base.
- O objeto `Whole` é o prop montado. Nos quebráveis, os pedaços `Piece_00`, `Piece_01`... vêm no mesmo arquivo, cada um com a origem no próprio centro e posicionado onde fica no prop montado: esconda os pedaços enquanto o prop está inteiro.
- A cor está na cor por vértice (`COLOR_0`) e a textura de cada material é cinza: o material multiplica as duas. Ligue a cor por vértice no material se o seu programa não ligar sozinho. Materiais sem brilho combinam com o visual: difuso simples, filtro bilinear e neblina por distância.
- Muitos props iguais numa cena: desenhe por instâncias (uma chamada de desenho por tipo de prop).

Exemplo em JavaScript, com o carregador de glTF da sua biblioteca web 3D:

```js
const catalog = await (await fetch("catalog.json")).json();
const def = catalog.models.find((p) => p.id === "wooden_box");
const glb = await gltfLoader.loadAsync(def.file);
const whole = glb.scene.getObjectByName("Whole");
const pieces = glb.scene.children.filter((o) => o.name.startsWith("Piece_"));
for (const p of pieces) p.visible = false; // só aparecem quando o prop quebra
scene.add(glb.scene);
```

## Física: derrubar, arremessar e quebrar

O `catalog.json` traz o que a física precisa de cada prop:

- `mass_kg` e `flies_when_hit` (leve o bastante para sair voando quando um carro bate); `fixed` (só nos fincados no chão, como o poste de telégrafo): corpo fixo, que segura o carro e não se mexe;
- `collider`: uma forma simples no espaço do prop, `box` (`center`, `half_extents`), `cylinder` (`center`, `radius`, `half_height`) ou `sphere` (`center`, `radius`). Na rampa de salto e no arco de largada a caixa é só o contorno: para o carro subir a rampa ou passar por baixo do arco, use a malha como colisor;
- `breakable` e `impact_resistance_ns`: o impulso, em N·s (kg·m/s), que quebra o prop. Uma regra simples que funciona bem: a cada passo da física, se `massa × variação de velocidade do prop no passo` passar da resistência, o prop quebra;
- `pieces`: para cada pedaço, o nó (`Piece_NN`), o `center` no espaço do prop, as meias medidas da caixa (`half_extents`) e a `mass_kg`. Ao quebrar, remova o corpo do prop inteiro e crie um corpo por pedaço na posição do prop girada (posição do prop + rotação × `center`), com a velocidade do prop (somada à rotação dele) e um pequeno empurrão para fora do centro. Pedaços leves podem sumir depois de alguns segundos.

Dicas do jogo onde os props nasceram:

- Crie os props dormindo e sem gravidade, poucos centímetros acima do chão, e ligue a gravidade só quando algo encostar neles: assim centenas de props na beira da estrada não custam nada até serem atingidos, e os finos (estacas, placas, arvoretas) não tombam sozinhos na encosta.
- Pedaços não precisam colidir entre si nem com os props inteiros: só com o chão e com os carros.
- Os raios da suspensão do carro devem ignorar os props, para o carro não "subir" num cone.
- Pesados (toras, rolos de feno, barreiras de concreto, pedras) seguram o carro; leves (cones, caixas de papelão, estacas) quase não tiram velocidade dele.

## Perguntas frequentes

### Em que formato estão os props?

Em glTF 2.0 binário (`.glb`), um arquivo por prop, com malhas, material e textura embutidos. As texturas também estão soltas em PNG na pasta `textures/`.

### Posso importar em qualquer motor de jogo ou programa 3D?

Sim, em qualquer motor, biblioteca web ou editor 3D que leia glTF 2.0. Não há extensões proprietárias: só malhas, cor por vértice, um material simples e uma textura PNG.

### Posso usar num jogo comercial?

Sim. Os props estão em domínio público (CC0 1.0): use, modifique e redistribua sem pedir licença nem dar crédito. O crédito é bem-vindo (veja [`CITATION.cff`](CITATION.cff)).

### Os props trazem marcas ou textos de empresas?

Não. Placas, totens, bancas, pódio e embalagens são genéricos, sem logotipo, marca, número ou texto de empresa real.

### Como sei quais quebram e em quantos pedaços?

No [`catalog.json`](catalog.json): `breakable`, `impact_resistance_ns`, `piece_count` e a lista `pieces` de cada prop. Nas tabelas acima, a coluna Quebra mostra o número de pedaços e a resistência.

### Usei uma versão antiga do pacote. O que mudou?

Desde dezembro de 2026 o pacote tem nome novo e tudo está em inglês: as pastas (`models/`, `previews/`, `textures/`), os ids e nomes de arquivo (`wooden_box.glb`), os campos do `catalog.json` e os objetos dentro dos `.glb` (`Whole`, `Piece_NN`). Os modelos são os mesmos, e cada prop do catálogo guarda o id antigo em `former_id`.

### Como foram feitos?

Por script, um prop por receita, com formas chanfradas, cor por vértice e texturas pequenas pintadas por material; os pedaços saem dos grupos do modelo (tábuas, caixas de uma pilha) ou de fatias do objeto inteiro.

## Licença

[CC0 1.0 Universal](LICENSE): domínio público. O crédito a Kayque Rotondo é bem-vindo.

## Como citar

Os metadados de citação estão em [`CITATION.cff`](CITATION.cff).
