# Recomp de Jogos

**Jogos presos em consoles antigos, recompilados. Começando por PS3 para PS5.**

[![Clique e veja o status de cada jogo que está sendo recompilado](imagens/botao-jogos.svg)](jogos/README.md)

![Desenho do recomp: o processador do PlayStation 3 à esquerda, uma chama no centro e o processador do PlayStation 5 à direita](imagens/recomp.svg)

Este é o meu projeto de **recomps**: pegar jogos da minha biblioteca que fizeram sucesso e ficaram presos em um console antigo, e recompilar cada um para um mais novo. O primeiro jogo já roda no PC, que é a etapa antes do console.

Recomp é a abreviação de *recompilação estática*. O programa do jogo é traduzido uma vez para uma linguagem comum e compilado de novo para o processador do outro console. O jogo continua o mesmo.

> Este repositório explica a engenharia. Não traz jogos, código de jogos, arquivos nem downloads.

## Do começo ao fim: como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#1b1816", "primaryTextColor": "#f2f2f2", "primaryBorderColor": "#ff6b1a", "lineColor": "#ff6b1a", "edgeLabelBackground": "#1b1816", "tertiaryTextColor": "#f2f2f2", "textColor": "#f2f2f2"}}}%%
flowchart TD
    A([O jogo de PS3, da minha biblioteca]) --> B[1. Separar o programa dos arquivos]
    B --> C[2. Mapear as funções]
    C --> D1[PPU para C++<br/>a lógica do jogo]
    C --> D2[SPU para C++<br/>física, animação e som]
    C --> D3[RSX para shaders<br/>o desenho na tela]
    D1 --> E[4. Encaixar o runtime<br/>memória, vídeo, som, controle e saves]
    D2 --> E
    D3 --> E
    E --> F[5. Recompilar para x86-64]
    F --> G[6. Testar no PC]
    G --> H{Rodou certo?}
    H -. Não: corrigir e voltar .-> C
    H -- Sim --> I[7. Levar para o PS5]
    I --> J([Recomp pronto])
```

As três caixas do meio são o passo 3, traduzir. A linha tracejada é a parte que mais se repete.

## De perto: uma instrução traduzida

Buscar um número na memória, como a energia de um personagem. Exemplo didático, não é código de nenhum jogo.

```asm
; No PS3, em PowerPC
lwz r5, 8(r4)
```

```cpp
// Traduzido para C++
ctx.r[5] = ler32(mem + (uint32_t)(ctx.r[4] + 8));
```

```asm
; No PC e no PS5, em x86-64
mov   eax, [rdi + 32]
add   eax, 8
mov   eax, [rsi + rax]
bswap eax
mov   [rdi + 40], rax
```

O `bswap` existe porque os dois consoles guardam o mesmo número em ordem contrária: `12 34 56 78` no PS3 e `78 56 34 12` no PS5.

## PS3 e PS5, peça por peça

| Peça | PS3 | PS5 | No recomp |
| --- | --- | --- | --- |
| Processador principal | 1 núcleo PowerPC a 3,2 GHz | 8 núcleos Zen 2 x86-64, até 3,5 GHz | Cada instrução PowerPC vira C++, e o compilador gera x86-64 |
| Processadores auxiliares | 6 SPE livres para o jogo, com 256 KB cada | Não existem | Cada SPE vira uma tarefa em um núcleo comum |
| Vídeo | RSX, da NVIDIA | AMD RDNA 2, 10,3 teraflops | Comandos e shaders são convertidos para a placa nova |
| Memória | 512 MB | 16 GB | Sobra espaço para imitar a memória antiga |
| Leitura do jogo | Blu-ray 2x, perto de 9 MB por segundo | SSD, 5,5 GB por segundo | A leitura do disco vira arquivos no SSD |

## Linguagens e softwares

| Ferramenta | Para quê |
| --- | --- |
| [ps3recomp](https://github.com/sp00nznet/ps3recomp) | Traduz PowerPC e SPU em C e C++. Uso uma cópia com correções feitas neste projeto |
| C e C++ | Código traduzido e runtime |
| Python | Triagem, tradução e leitura dos resultados |
| PowerShell | Abre o jogo, aperta os botões sozinho e guarda o registro dos testes |
| HLSL e Direct3D 12 | Imagem no PC. No PS5, o plano é usar Vulkan |
| Clang, CMake e Ninja | Compilam tudo para x86-64 |
| FFmpeg | Vídeos e som do jogo |
| RPCS3 | Emulador de código aberto, usado como referência para comparar |

## Que jogos entram

- Fez muito sucesso na época.
- Está na minha biblioteca.
- Ficou preso no console antigo. Nesta primeira etapa, no PS3.
- Tem chance real de um recomp completo.

[Veja os jogos em recompilação e quanto falta em cada um](jogos/README.md).

## Mais

A página completa fica em [danvaz.com.br](https://www.danvaz.com.br/ignyz/projetos/recomp-de-jogos/).

Projeto pessoal, sem ligação com a Sony nem com os estúdios dos jogos. PlayStation e os outros nomes pertencem às suas empresas.
