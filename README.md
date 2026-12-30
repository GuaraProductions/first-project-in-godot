# First Project in Godot (Action RPG 2D)

> Meu primeiro projeto desenvolvido na **Godot Engine** — um protótipo de **Action RPG 2D** em pixel art (com movimentação em 8 direções, ataque de espada, rolamento/esquiva, corte de grama, morcegos inimigos com patrulha e perseguição, sistema de vida por corações e efeitos de *hit flash*), originalmente criado em Godot 3.2 e migrado para **Godot 4.8**.

**Versão do Godot:** Godot 4.8 (`GL Compatibility`)

![Gameplay do Action RPG 2D](docs/media/gameplay.png)

## Sobre o projeto

Este projeto foi desenvolvido acompanhando a série clássica de tutoriais **"Make an Action RPG in Godot 3.2"** do canal **HeartBeast** ([`uheartbeast/youtube-tutorials`](https://github.com/uheartbeast/youtube-tutorials)), com sprites personalizados e experimentos próprios (como o carro adicionado ao mapa).

### Mecânicas incluídas

- **Jogador ([`Player.gd`](scripts/Player/Player.gd) / [`Player.tscn`](scripts/Player/Player.tscn)):** Máquina de estados (`MOVE`, `ROLL`, `ATTACK`) com `AnimationTree`, invencibilidade temporária e efeito de *hit flash* ([`hit_flash.gdshader`](scripts/Misc/hit_flash.gdshader)).
- **Inimigos ([`Bat.gd`](scripts/Enemies/Bat.gd) / [`Bat.tscn`](scripts/Enemies/Bat.tscn)):** Morcegos com estados `IDLE`, `WANDER` ([`WanderController.gd`](scripts/Enemies/WanderController.gd)) e `CHASE` ([`PlayerDetection.gd`](scripts/Enemies/PlayerDetection.gd)), *knockback*, colisão suave ([`SoftCollision.gd`](scripts/Misc/SoftCollision.gd)) e animação de morte.
- **Combate e Interação:** Sistema desacoplado de [`Hitbox`](scripts/Hitbox/Hitbox.gd) / [`Hurtbox`](scripts/Hitbox/Hurtbox.gd), estatísticas globais ([`Stats.gd`](scripts/Misc/Stats.gd) e autoload [`PlayerStats.tscn`](scripts/Player/PlayerStats.tscn)), barra de corações ([`HealthUI.gd`](scripts/Player/HealthUI.gd)) e moitas de grama cortáveis ([`Grass.gd`](scripts/World/Grass.gd)).

## Controles

| Tecla | Ação |
| --- | --- |
| **`W` `A` `S` `D`** ou **Setas** | Movimentar o personagem |
| **`X`** ou **`L`** | Atacar com a espada (`attack`) |
| **`Z`** ou **`K`** | Rolar / esquivar (`roll`) |

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/GuaraProductions/first-project-in-godot.git
   cd first-project-in-godot
   ```
2. Abra a **Godot 4.8**, clique em **Importar** e selecione [`project.godot`](project.godot).
3. Pressione **F5** para iniciar a cena principal [`scenes/World.tscn`](scenes/World.tscn).

## Estrutura do Projeto

- [`project.godot`](project.godot) — Configurações do projeto (Godot 4.8, filtro pixel-art nearest-neighbor e mapa de entrada)
- [`scenes/World.tscn`](scenes/World.tscn) — Cena principal do mundo jogável
- [`scripts/Player/`](scripts/Player/) — Jogador ([`Player.tscn`](scripts/Player/Player.tscn), [`Player.gd`](scripts/Player/Player.gd), [`Sword.gd`](scripts/Player/Sword.gd)), câmera ([`Camera2D.tscn`](scripts/Player/Camera2D.tscn)), HUD de vida ([`HealthUI.tscn`](scripts/Player/HealthUI.tscn), [`HealthUI.gd`](scripts/Player/HealthUI.gd)) e autoload [`PlayerStats.tscn`](scripts/Player/PlayerStats.tscn)
- [`scripts/Enemies/`](scripts/Enemies/) — Morcego ([`Bat.tscn`](scripts/Enemies/Bat.tscn), [`Bat.gd`](scripts/Enemies/Bat.gd)), detecção ([`PlayerDetection.gd`](scripts/Enemies/PlayerDetection.gd)) e patrulha ([`WanderController.gd`](scripts/Enemies/WanderController.gd))
- [`scripts/Hitbox/`](scripts/Hitbox/) — [`Hitbox.gd`](scripts/Hitbox/Hitbox.gd) e [`Hurtbox.gd`](scripts/Hitbox/Hurtbox.gd)
- [`scripts/Effects/`](scripts/Effects/) — Efeitos animados de acerto, corte de grama e morte de inimigos ([`Effect.gd`](scripts/Effects/Effect.gd))
- [`scripts/World/`](scripts/World/) — Árvores, arbustos e grama cortável ([`Grass.tscn`](scripts/World/Grass.tscn), [`Tree.tscn`](scripts/World/Tree.tscn), [`bush.tscn`](scripts/World/bush.tscn))
- [`scripts/Misc/`](scripts/Misc/) — [`Stats.gd`](scripts/Misc/Stats.gd), [`SoftCollision.gd`](scripts/Misc/SoftCollision.gd), [`PlayerHurtSound.gd`](scripts/Misc/PlayerHurtSound.gd) e shader [`hit_flash.gdshader`](scripts/Misc/hit_flash.gdshader)
- [`resources/`](resources/) — Sprites em pixel art, efeitos sonoros e música

## Créditos

- Baseado na série **"Make an Action RPG in Godot 3.2"** de **HeartBeast** ([`uheartbeast/youtube-tutorials`](https://github.com/uheartbeast/youtube-tutorials)).

## Licença

Este projeto está licenciado sob os termos de [`LICENSE`](LICENSE).
