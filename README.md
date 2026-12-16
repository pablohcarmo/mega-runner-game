# Mega Runner

Projeto educacional de jogo de corrida e obstáculos em **2D**, desenvolvido durante meu período de aprendizado com a Unity e C#, acompanhando o curso [Aprenda Unity](https://aprendaunity.com.br/). Este repositório registra como eu estruturava e resolvia problemas naquele momento; os scripts foram preservados com suas decisões originais sempre que possível.

## O jogo

O personagem corre enquanto o jogador salta ou desliza para evitar obstáculos. O projeto inclui animações, efeitos sonoros, pontuação, recorde salvo localmente e telas de abertura, menu, partida e fim de jogo.

| Menu inicial | Partida | Pontuação e recorde |
| :---: | :---: | :---: |
| <img src="docs/images/menu.png" alt="Menu inicial de Mega Runner com o botão Start" width="240"> | <img src="docs/images/gameplay.png" alt="Mega Man saltando sobre um obstáculo durante a partida" width="240"> | <img src="docs/images/score.png" alt="Tela de fim de jogo com pontuação, recorde e opções para jogar novamente" width="240"> |

| Plataforma | Ação | Controle |
| --- | --- | --- |
| Editor da Unity | Saltar | Clique esquerdo do mouse |
| Editor da Unity | Deslizar | Clique direito do mouse |
| Dispositivo com toque | Saltar | Deslizar o dedo para cima |
| Dispositivo com toque | Deslizar | Deslizar o dedo para baixo |

Os gestos dependem de um deslocamento mínimo configurado no componente do personagem.

## Aprendizado e implementação

- Organização do jogo com cenas, prefabs e componentes da Unity.
- Controle do personagem com `Rigidbody2D`, detecção de chão e troca de colisores nas ações de salto e deslize.
- Geração de obstáculos e contagem de pontos quando o personagem os ultrapassa.
- Uso de `PlayerPrefs` para guardar pontuação e recorde no dispositivo.
- Interface com Unity UI (uGUI), animações e reprodução de áudio.

O código e a lógica de programação foram escritos por mim durante o curso. O projeto é uma demonstração de aprendizado, não uma implementação atualizada segundo padrões modernos de arquitetura de jogos.

## Versões da Unity

O projeto publicado inicialmente foi salvo na **Unity 5.3.6f1**. Uma cópia foi importada e testada na **Unity 6 (6000.6.12f1)**: o fluxo de jogo funcionou sem erros de execução. Para essa migração, a referência `Rigidbody2D.velocity` em `Assets/Scripts/barreira.cs` foi atualizada para `Rigidbody2D.linearVelocity`, e a dependência `com.unity.ugui` foi adicionada para manter a interface original.

O Editor ainda pode mostrar avisos de APIs antigas e de escala de `BoxCollider`. Eles foram mantidos para preservar a implementação histórica; quem modificar colisões deve conferir a geometria no Editor.

## Estrutura do projeto

- `Assets/Scripts/`: código C# do jogo.
- `Assets/Scenes/`: cenas da interface e da partida.
- `Assets/Prefab/` e `Assets/Animations/`: objetos reutilizáveis e animações.
- `Packages/` e `ProjectSettings/`: dependências e configurações da versão migrada.

Para abrir a versão migrada, use a versão do Editor indicada em `ProjectSettings/ProjectVersion.txt`. Caso a interface não seja reconhecida, confira no Package Manager se **Unity UI (uGUI)** está instalada. A pasta `Library/` é cache local gerado pela Unity e não é necessária no controle de versão.

## Autoria, recursos e licença

Este é um projeto de estudo independente, sem vínculo oficial com a Capcom. Os personagens e recursos associados a Mega Man não foram criados por mim. Outros arquivos gráficos, fontes e áudios também podem ter origem em terceiros; a procedência e as permissões de redistribuição de cada arquivo devem ser verificadas antes de reutilização ou publicação de builds.

A licença [MIT](LICENSE) se aplica **somente ao código C# original de minha autoria em `Assets/Scripts/`**. Ela não concede direitos sobre personagens, imagens, fontes, músicas, efeitos sonoros ou builds que os incluam. O fato de um arquivo estar neste repositório não significa que ele possa ser redistribuído ou utilizado comercialmente.
