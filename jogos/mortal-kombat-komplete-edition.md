[Voltar para os jogos em recompilação](README.md)

# Mortal Kombat Komplete Edition

<img src="../imagens/mortal-kombat-komplete-edition.webp" alt="Capa da caixa de PS3 do Mortal Kombat Komplete Edition" width="240">

**PlayStation 3 para PlayStation 5.** O primeiro jogo do projeto. No PC, o modo história já vai até perto do final, a cerca de 60 quadros por segundo. No PS5, ainda não rodou.

Situação em 26/12/2026: em teste no PC, com o projeto em pausa.

## Quanto está pronto

![40% pronto, por etapa](../imagens/mortal-kombat-progresso.svg)

Cada etapa tem um peso, conforme o trabalho que dá. A soma do que já foi feito é 40%.

| Etapa | Feito | Situação |
| --- | --- | --- |
| Tradução do código | 10 de 10 | O programa principal foi traduzido por inteiro para C++. Alguns trechos pequenos dos processadores auxiliares ainda são interpretados. |
| Rodar no PC, do começo ao fim | 14 de 25 | O modo história chegou à cena 117, e a última é a 127. Os outros modos ainda não foram testados. |
| Velocidade | 8 de 10 | As lutas ficam perto dos 60 quadros por segundo, que é a meta. Ainda há quedas e pausas em algumas arenas. |
| Imagem e som fiéis ao original | 8 de 15 | Os defeitos de imagem encontrados até aqui foram corrigidos. Falta comparar com o original o som, o golpe de raio-X e um uniforme. |
| 4K, opção no menu e controle do PS5 na tela | 0 de 15 | Começa quando o jogo inteiro estiver certo no PC. |
| Versão para o PS5 | 0 de 25 | É a última etapa. O jogo ainda não rodou no console. |

## O que já funciona e o que falta

- [x] O jogo abre no PC, com menus, vídeos e som.
- [x] O modo história roda até a cena 117, com o Nightwolf na Catedral. A última é a 127.
- [x] As lutas rodam a cerca de 60 quadros por segundo.
- [x] O progresso da história fica salvo e continua depois de fechar o jogo.
- [x] O bloco transparente ao lado do lutador, os personagens borrados e as texturas trocadas foram corrigidos.
- [ ] Terminar o modo história.
- [ ] Testar o controle de PlayStation dentro do jogo. A leitura do controle já funciona fora dele.
- [ ] Eliminar as pausas que acontecem na primeira vez que um efeito aparece.
- [ ] Comparar com o original o som, o golpe de raio-X e o uniforme do Stryker.
- [ ] Testar os outros modos, personagens e arenas.
- [ ] Colocar 4K, a opção no menu e o controle do PS5 na tela.
- [ ] Levar o jogo para o PS5.
- [ ] Revisar as legendas em português que o jogo já traz. Fica por último.

## Em números

| Número | O que é |
| --- | --- |
| **59.203** | funções do processador principal traduzidas |
| **117** | programas dos processadores auxiliares encontrados no jogo |
| **407** | funções do sistema do PS3 que o jogo usa |
| **502 MB** | de código C++ gerado pela tradução |
| **11,5 min** | para compilar tudo do zero |
| **59,6** | quadros por segundo em uma luta de 5 minutos e meio (mediana) |

## Problemas já resolvidos

### O filme em câmera lenta

- **Sintoma:** Depois de uns 34 segundos, a cena de abertura passava a mostrar uma imagem a cada cinco trocas de tela.
- **Causa:** Cada imagem deveria avançar o relógio do vídeo em 3.000 unidades. O recomp avançava só 3, e na imagem 1.017 o jogo desistia de acompanhar.
- **Correção:** O recomp passou a calcular o tempo de cada imagem e do som. A cena inteira toca a 30 imagens por segundo.

### A tela de tamanho zero

- **Sintoma:** Os vídeos não apareciam e os textos ficavam um em cima do outro.
- **Causa:** A lista de resoluções da TV estava 20 bytes fora do lugar. O jogo entendia que a tela media 0 por 0.
- **Correção:** A lista foi para a posição certa, e o jogo passou a enxergar a TV.

### A luta que parava sozinha

- **Sintoma:** Três de quatro testes seguidos da luta terminavam em travamento.
- **Causa:** Um processador auxiliar podia ler 128 bytes de memória no meio de uma gravação e receber metade velha e metade nova.
- **Correção:** A leitura é refeita quando isso acontece. Os três testes seguintes passaram limpos, com uns 2 minutos de luta cada.

### Os lutadores borrados

- **Sintoma:** O cenário aparecia nítido, mas os personagens saíam borrados.
- **Causa:** O último desenho de cada quadro usa uma marcação para separar lutador e cenário. Essa marcação chegava sempre zerada, e o lutador recebia a imagem de baixa resolução.
- **Correção:** A cópia da imagem passou a levar a marcação junto. Os personagens ficaram nítidos, sem perder velocidade.

### A Kitana verde e vermelha

- **Sintoma:** Depois de umas quatro ou cinco arenas seguidas, a pele e a roupa de um lutador apareciam com manchas verdes e vermelhas.
- **Causa:** O jogo guarda cópias das imagens de sangue e ferimentos. Só havia lugar para 32, e as que sobravam liam restos de outra textura.
- **Correção:** Agora há lugar para uma cópia de cada imagem. A mesma sequência de arenas foi repetida, e a Kitana apareceu certa.

### O travamento no Inferno

- **Sintoma:** No capítulo 3 da história, a tela congelava na cena do Inferno.
- **Causa:** O endereço de volta de algumas chamadas era calculado errado. Cada uma deixava uma chamada pendurada, até passar de 2.000.
- **Correção:** O tradutor passou a guardar o endereço antes da chamada. A cena passou nas duas repetições e chegou à luta.

## Próximo passo

O projeto está em pausa. Na volta, testar o controle dentro do jogo e terminar o modo história no PC.

---

Projeto pessoal, sem ligação com os donos do jogo e do console. O nome e a capa pertencem às suas empresas e aparecem só para identificar o jogo. Este repositório não traz jogo, arquivos nem downloads.
