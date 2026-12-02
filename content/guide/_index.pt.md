+++
title = "Melhores configurações do Boosteroid: navegador, resolução 4K e 120 FPS"
description = "Qual navegador usar no Boosteroid, como mudar a resolução ou jogar em 4K, e as configurações que deixam a imagem mais nítida e o input lag menor."
template = "guide.html"

[extra]
updated = "2026-12-02"
+++

O Boosteroid roda no seu navegador, então é ele, junto com algumas configurações, que define a nitidez da imagem e a resposta do jogo. Este guia mostra o melhor navegador, como mudar a resolução e as configurações que recomendamos. Para as opções que o Boosteroid não mostra, ele usa o [Boosteroid Optimizer Plus](/pt/), um script gratuito e de código aberto.

## Melhor navegador para o Boosteroid

**Use o Google Chrome ou o Microsoft Edge.** Os dois decodificam vídeo AV1 e HEVC na placa de vídeo. Os dois também têm WebGPU: o Optimizer Plus usa isso para desenhar a imagem em uma thread separada, assim o mouse nunca trava o vídeo. Brave e Opera usam o mesmo motor e também funcionam.

O Firefox funciona, mas não tem WebGPU, então o script usa WebGL2. No Mac, use também o Chrome ou o Edge.

Em qualquer navegador, deixe a aceleração de hardware ligada. Nas configurações de Sistema do navegador, ative **Usar aceleração gráfica quando disponível**.

## Como mudar a resolução no Boosteroid

Sem script, o player web do Boosteroid escolhe a resolução pela sua tela. Uma tela 1080p recebe no máximo 1080p, e telas ultrawide costumam ficar com barras pretas.

Com o Optimizer Plus:

1. Instale o [Tampermonkey](https://www.tampermonkey.net/) e depois [instale o script](https://raw.githubusercontent.com/optimizerplus/optimizer-plus/main/Boosteroid-Optimizer-Plus.user.js).
2. No painel do Boosteroid, abra o widget flutuante do Optimizer Plus, escolha uma resolução e recarregue a página. Durante o jogo, você também pode abrir o menu do jogo, escolher a resolução no painel do Optimizer Plus e clicar em **Aplicar**.
3. Uma mensagem mostra a resolução que você realmente recebe. Se ela disser que o stream continua na resolução antiga, recarregue a página.

A lista mostra só as resoluções que o servidor do Boosteroid aceita: 16:9 e 16:10 até 4K (3840×2160), ultrawide 21:9 (2560×1080, 3440×1440) e 32:9 (3840×1080). **Auto** usa a resolução nativa da sua tela.

### Como jogar em 4K no Boosteroid

Escolha **3840×2160 (4K)**. Você não precisa de uma tela 4K: numa tela 1080p ou 1440p, o navegador reduz o stream 4K e a imagem fica mais nítida do que um stream 1080p. O 4K precisa de uma internet rápida e estável e de uma placa de vídeo que decodifique vídeo 4K por hardware. Se aparecer a mensagem "Video decoder overloaded", escolha uma resolução menor ou 60 FPS.

## Melhores configurações para o Boosteroid

- **120 FPS, mesmo em uma tela de 60 Hz.** Escolha nas configurações de stream do Boosteroid; o script libera essa opção em qualquer tela. Nos nossos testes a 35 Mbps, 120 FPS reduziu o tempo que cada quadro espera no buffer de recepção de 12–14 ms para 4–5 ms, e um novo quadro chegava a cada 8 ms em vez de 17 ms. Em uma tela de 60 Hz, o navegador pula os quadros que a tela não consegue mostrar. Isso é normal.
- **Codec: automático.** O script escolhe AV1 quando a sua placa de vídeo decodifica por hardware (por exemplo NVIDIA RTX série 30 ou mais nova, ou Intel Arc), e HEVC ou H.264 nos outros casos. O AV1 dá uma imagem mais nítida com o mesmo bitrate.
- **Bitrate: deixe com o Boosteroid.** O script nunca força o bitrate. Se a imagem ficar quadriculada, o limite é a sua conexão.
- **Preset:** Competitivo para jogos de tiro (o menor processamento), Cinematográfico para jogos de história, Conforto para sessões longas, Qualidade Perfeita em uma placa de vídeo forte. Os filtros avançados ficam desligados até você ativar.
- **Modo de Desempenho** em notebooks e placas de vídeo fracas: filtros mais leves e mais FPS.

## Como diminuir o input lag

- Use cabo de rede (Ethernet). No Wi-Fi, use 5 GHz e fique perto do roteador.
- Pare downloads, vídeos e outras abas pesadas enquanto joga.
- O Optimizer Plus já ajusta o buffer de recepção e, em jogos de tiro, envia os movimentos do mouse assim que o mouse os registra.

## Resumo rápido

1. Chrome ou Edge, com aceleração de hardware ligada.
2. Boosteroid Optimizer Plus instalado.
3. Resolução em Auto, ou 4K para uma imagem mais nítida.
4. 120 FPS.
5. Codec automático, bitrate por conta do Boosteroid.
6. Cabo de rede.

> O Boosteroid Optimizer Plus é um projeto gratuito feito por fãs. Ele não é feito pela Boosteroid.
