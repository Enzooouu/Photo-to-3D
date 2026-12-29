# photo-to-3d: bichos 3D para jogos

**Feita principalmente para modelos low poly facetados, daqueles com as faces aparecendo.**

Skill para o Claude com um fluxo de criação de animais 3D low poly para jogos: folha de vistas em IA, geração do modelo, conserto e redução no Blender, corte em partes para animar, variações de cor, exportação e montagem no jogo.

Serve para qualquer motor que importe GLB ou FBX. Foi usado de verdade num jogo no Roblox, que tem uma seção opcional própria; em Unity, Godot, Unreal e web ainda não foi testado.

*A Claude skill (in Portuguese) for making faceted low poly 3D animals (visible flat faces) for any game engine, from AI reference sheets to a light, animatable model.*

## Como funciona

Você pede um bicho e o Claude segue este caminho, mostrando o resultado para você aprovar antes de seguir:

1. **Desenho:** o Claude escreve o prompt e você (ou ele, se tiver a ferramenta) gera uma folha com o bicho visto de 7 lados.
2. **Recorte:** a folha vira 7 imagens, uma por lado, e o Claude confere se elas combinam entre si.
3. **3D:** as imagens vão para o gerador de 3D, que devolve um arquivo GLB.
4. **Conserto:** o Claude procura os erros comuns da IA, como orelha a mais, perna solta e buraco, e arruma no Blender.
5. **Redução:** o modelo cai de umas 50 mil faces para 2 a 4 mil triângulos, sem perder a cara do original.
6. **Partes:** cabeça, pernas, rabo e asas são separados para o bicho poder se mexer.
7. **Cores:** se você quiser, saem variações do mesmo modelo, como albino e iridescente.
8. **Jogo:** o Claude exporta e ajuda a montar no motor que você usa.

A skill é um guia em texto: ela diz ao Claude o que fazer, em que ordem e quais erros evitar.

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
