# photo-to-3d: bichos 3D para jogos

**Feita principalmente para modelos low poly facetados, daqueles com as faces aparecendo.**

Skill para o Claude com um fluxo de criação de animais 3D low poly para jogos: folha de vistas em IA, geração do modelo, conserto e redução no Blender, corte em partes para animar, variações de cor, exportação e montagem no jogo.

Serve para qualquer motor que importe GLB ou FBX. Foi usado de verdade num jogo no Roblox, que tem uma seção opcional própria; em Unity, Godot, Unreal e web ainda não foi testado.

*A Claude skill (in Portuguese) for making faceted low poly 3D animals (visible flat faces) for any game engine, from AI reference sheets to a light, animatable model.*

## Instalar

**Claude Code:** copie a pasta `photo-to-3d` para `~/.claude/skills/` (todos os projetos) ou `.claude/skills/` (só um projeto).

**claude.ai:** compacte a pasta `photo-to-3d` em ZIP e envie na área de skills das configurações.

Depois é só pedir, por exemplo: "faz uma capivara 3D pro meu jogo".

## O que você precisa

- um gerador de imagem
- um gerador de 3D por imagens que aceite várias vistas. Não tem um? Use o [Hunyuan 3D](https://3d.hunyuan.tencent.com), que é o que a gente usou
- Blender
- o motor do seu jogo

## O que não está aqui

Os scripts de Blender e do jogo do projeto original não estão incluídos. A skill descreve cada etapa, os valores que funcionaram e os erros comuns; o Claude escreve os scripts para o seu caso.

## Licença

[MIT](LICENSE). Projeto independente, sem vínculo com as empresas e os programas citados.
