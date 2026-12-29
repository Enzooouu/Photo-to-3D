---
name: photo-to-3d
description: Cria bichos 3D low poly facetados (faces aparecendo) para jogos em qualquer motor, da folha de vistas em IA até o modelo leve, em partes animáveis e com variações de cor. Usar ao gerar, reduzir, consertar ou importar um animal 3D.
---

# Bichos 3D low poly para jogos

**Feita principalmente para modelos low poly facetados, com as faces aparecendo.** Para modelo realista ou liso, os prompts, as metas de triângulos e o acabamento daqui não servem direto.

Fluxo completo: folha de vistas (IA de imagem) → recortes → modelo 3D por IA (multivistas) → conserto e redução no Blender → partes e juntas → variações de cor → exportação → montagem no motor do jogo.

Serve para qualquer motor que importe GLB ou FBX (Roblox, Unity, Godot, Unreal, web). Os valores vêm de um jogo feito no Roblox; nos outros motores o fluxo ainda não foi testado, então confirme os limites do seu. O que é só do Roblox está na seção 10.

Faça **um bicho por vez** e mostre o resultado em cada ponto marcado com **[OK]** antes de seguir. Leve o primeiro bicho até o jogo antes de produzir em série: erro de escala, eixo ou textura só aparece lá.

Esta skill não traz scripts prontos. Escreva os scripts de Blender para o caso em mãos, seguindo os critérios abaixo, e teste cada um numa cópia.

## Regras que valem sempre

- Nunca edite o GLB original. Trabalhe em cópia e salve um arquivo novo a cada etapa.
- O desenho ganha: não alise a ponto de "derreter" facetas, olhos e marcas.
- A cara do modelo leve precisa ser igual à do original: olho, nariz, focinho, orelha e marcas.
- Avalie com sinceridade: aponte os defeitos antes dos elogios.
- Peça autorização antes de enviar qualquer coisa a uma conta ou loja da pessoa.

## 1. Escolher o bicho

- Prefira silhuetas bem diferentes entre si, inclusive depois de uma variação branca: dois bichos parecidos ficam iguais sem a cor.
- Quadrúpedes são os mais fáceis de animar. Cobras são difíceis de modelar e animar.
- Pernas muito finas (caranguejo, ave pernalta) costumam sair quebradas do gerador 3D.
- Use a cor que o público já associa ao bicho, mesmo que a real seja outra.
- Se a plataforma tiver filtro de texto, confira se ele censura o nome.

## 2. Folha de vistas

Peça ao gerador de imagem uma folha única com 7 vistas do mesmo bicho, na mesma pose e escala: frente, costas, lado esquerdo, lado direito, 45° esquerda, 45° direita e topo.

**Não use a vista de baixo.** As patas dela raramente batem com as laterais e o gerador 3D cria pernas soltas.

Modelo de prompt:

```text
Character reference sheet of a [ANIMAL], 7 views of the exact same animal:
front, back, left side, right side, 45° left, 45° right, top.
Low poly, blocky, large crisp angular facets, flat solid colors.
Standing in a neutral pose, legs separated, natural proportions:
[neck, legs, muzzle, ears and tail described from the real animal].
Colors: [main color], [markings and where they are].
Eyes: simple solid black dots, no ring, no shine. Neutral expression.
Plain white background, even light, no shadows, no text.
It must not look like a [similar animal].
```

O que aprendemos com os prompts:

- Descreva a silhueta real do animal. Anexar a folha de outro bicho faz o novo herdar a forma dele.
- Uma foto do animal real como referência ajuda quando o texto não resolve.
- Mude poucas coisas por tentativa. Pedir muitas correções juntas piora o resultado.
- Olho com aro, cara comprida e boca fina deixam o bicho assustador. Peça olho em ponto, focinho curto e nenhuma linha de boca.
- Bolinhas e pintas podem virar **furos** no 3D. Gere sem elas e pinte depois na textura.
- Manchas assimétricas parecem naturais; simétricas parecem padronagem.
- Bicho branco precisa de fundo colorido (azul, por exemplo) para recortar bem.
- Trocas simples de cor: edite a imagem, sem gastar outra geração.

Antes de recortar, confira se orelhas, patas, rabo e manchas caem no mesmo lugar em todas as vistas. **[OK]**

Recorte com caixas definidas à mão, uma imagem por vista:
`<bicho>_1_frente.png`, `_2_costas`, `_3_esquerda`, `_4_direita`, `_5_45_esquerda`, `_6_45_direita`, `_7_topo`.

## 3. Gerar o 3D

Se a pessoa já tem um gerador de 3D por imagens, use o dela, de preferência um que aceite várias vistas. **Se não tem, use o [Hunyuan 3D](https://3d.hunyuan.tencent.com)**, da Tencent. Sem ferramenta que acesse o site, peça para a pessoa subir os recortes e mandar o GLB de volta.

Foi com o Hunyuan que este fluxo foi feito: modo multivistas, com **50 mil faces** e **textura 2K**. Confira os dois valores antes de gerar: um pedido com a configuração errada volta com milhões de faces. Exporte em GLB.

## 4. Inspecionar o GLB

Renderize de frente, costas, lados, 45°, por baixo e a cabeça de perto. Procure:

- [ ] orelhas ou chifres duplicados, inclusive uma segunda orelha só pintada
- [ ] pernas, cascos ou pedaços soltos
- [ ] buraco ou fenda debaixo do rabo: tampe e pinte da cor do pelo, porque pode parecer anatomia e dar problema de moderação
- [ ] pintas afundadas
- [ ] caroços no ombro, no rabo e nos calcanhares

Conserte antes de reduzir. Cada conserto é específico do bicho; não aplique em lote.

## 5. Reduzir no Blender, sem janela

Rode um Blender por vez:

```bash
blender -b --factory-startup --python-exit-code 1 --python SCRIPT.py -- ARG1 ARG2
```

Ordem do trabalho:

1. Importar o GLB, tirar as fotos de "antes" e salvar o `.blend`.
2. Reduzir a malha.
3. Assar a pintura do original na malha leve, em 1024. Assar em 2048 pode faltar memória em PC comum.
4. Acertar os tons e tirar só o serrilhado da divisa entre as cores. Não borre a textura inteira.
5. Pôr a cabeça do original no corpo leve: achar o corte do pescoço, reduzir a cabeça bem menos que o corpo e costurar sem degrau.
6. Renderizar antes e depois, lado a lado, de frente, de costas e o rosto. **[OK]**

Metas de triângulos do bicho inteiro:

| Tipo | Triângulos |
|---|---|
| Maioria | 2.000 |
| Corpo grande ou forma complexa | 2.500 |
| Destaque, com crina ou parecido | 3.500 |
| Galhada ou muitos detalhes | 4.000 |
| Com a cabeça do original | teto de 3.500 a 4.000 |

Perto de mil triângulos o resultado ficou feio até em bicho pequeno. Vários bichos aparecem juntos na tela, então o orçamento é o do aparelho mais fraco que o jogo atende. Para PC ou bicho visto de muito perto, dá para subir.

Use Cycles na CPU para as fotos. O Workbench travou sem janela no nosso caso.

## 6. Cortar em partes

Separe corpo, cabeça, cada perna, rabo e asas. Cada parte guarda o ponto de giro da junta.

- O plano de corte da perna da frente não pode coincidir com o da de trás, senão abre buraco.
- Tampe os dois lados de cada corte.
- Deixe a folga da emenda mínima: ela vira um risco visível quando o bicho é ampliado.
- Comece copiando os cortes de um bicho de corpo parecido.
- Com a cabeça do original há **duas texturas**, corpo e cabeça. Todos os passos seguintes precisam tratar as duas.

Gire cada parte até o extremo da animação e renderize. Não pode abrir fenda. **[OK]**

## 7. Variações de cor

Uma variação é o mesmo modelo com outra textura, sem malha nova.

- **Albino:** vários tons de branco e cinza claro. Casco, chifre, bico, focinho e garra em cinza claro; tudo no mesmo branco apaga o desenho.
- **Iridescente:** cor pela direção de cada faceta, como um mapa de normais. Sem brilho metálico.
- Mantenha de leve as marcas que definem o bicho, como anéis do rabo e pintas.
- Animal que já é branco precisa de outra ideia no lugar do albino.

Mostre normal e variações lado a lado, de frente e de costas. **[OK]**

## 8. Exportar

- Apague as cores de vértice antes de exportar: elas podem multiplicar a textura e escurecer o bicho no jogo.
- Exporte um GLB (ou FBX, se o motor preferir) com as partes nomeadas e um JSON com os pontos de giro.
- Evite silhuetas que possam ser lidas como violência ou anatomia, principalmente em jogo para crianças.

## 9. Montar no motor

Salve uma cópia do projeto e teste com um bicho só.

- Confira escala e eixos primeiro. O Blender usa Z para cima; muitos motores usam Y. Teste o ponto de giro com uma perna antes de aplicar em tudo.
- Use um material fosco. Brilho deixa o bicho com cara de plástico ou balão.
- Pré-carregue as texturas, senão o bicho pode aparecer sem pintura na primeira vez.
- Guarde junto do modelo o tipo de animação (quadrúpede, pulo, ave), o ponto de giro de cada parte e as texturas de variação.
- O ID interno do bicho nunca muda depois que há saves de jogadores. O nome mostrado pode mudar.

## 10. Só para Roblox (opcional)

Pule esta seção em outros motores.

- **Limite:** 20 mil triângulos por malha.
- **Envio:** pelo Studio ou pelo Open Cloud, `POST https://apis.roblox.com/assets/v1/assets`, modelo como `Model` e textura como `Image`, até 20 MB por arquivo. Consulte `GET /assets/v1/operations/{operationId}` até terminar e leia `moderationState`. Veja a [documentação](https://create.roblox.com/docs/cloud/guides/usage-assets).
- Um arquivo por vez. Se algo for recusado, pare e avise a pessoa; não reenvie igual. "Approved" não garante que a conta nunca receba aviso.
- Nunca escreva a chave de API em script, log ou repositório. Leia de variável de ambiente.
- Guarde os IDs devolvidos num JSON.
- **Montagem:** um `Model` por bicho, com `PrimaryPart` no corpo. Se a animação for por `CFrame`, deixe as partes ancoradas e sem colisão. Guarde os dados do bicho em atributos.
- **Eixos:** no nosso fluxo, o ponto `(x, y, z)` do Blender virou `(-x, z, y)`.
- **Material:** `Plastic`. O `SmoothPlastic` deixou os bichos brilhantes demais.
- **Texturas:** pré-carregue com `ContentProvider:PreloadAsync`.

## Conferência final

- [ ] Frente, costas e rosto iguais ao original, sem buraco nem parte a mais
- [ ] Partes girando sem abrir fenda
- [ ] Normal e variações com textura em todas as partes
- [ ] Tamanho certo ao lado do personagem do jogador
- [ ] Nenhum erro no console
- [ ] Taxa de quadros boa com muitos bichos na tela, no aparelho mais fraco que o jogo atende
