# Disco de César

Apresentação interativa em tela cheia para a oficina de criptografia do Colégio Marista.

Página única, sem dependências: basta abrir `index.html` no navegador.

## A ideia da oficina

O caminho é o da **decifração**: primeiro chega a mensagem em símbolos, depois vem a
tradução. A turma não sabe a chave — gira o disco passo a passo e observa a leitura se
refazer embaixo, até que os rabiscos virem português. Achar a posição certa *é* decifrar.

## Os dois slides

**1 · Abertura** — título e a explicação do que é o disco, em linguagem de 3º ao 5º ano:
César precisava mandar recados que o inimigo não lesse, e resolveu com uma roda. Três
cartões contam as duas rodas, o giro e a chave, e uma tirinha animada mostra a palavra
SEGREDO virando sinais e voltando.

**2 · A roda** — o disco e o painel, em tela cheia.

### Teclado

| Tecla | Na abertura | Na roda |
| --- | --- | --- |
| ← → | passa de slide | **gira o anel**, um passo por toque |
| ↑ ↓ | — | gira o anel |
| PageUp / PageDown | passa de slide | passa de slide |
| Espaço | avança | avança |
| Home / End | primeiro / último slide | primeiro / último slide |
| F | tela cheia | tela cheia |

No slide da roda as setas são do disco — é o que a mão quer fazer ali — e não é preciso
clicar nele antes. A troca de slide fica com PageUp/PageDown, Home/End, as bolinhas e os
botões da barra. Nada disso rouba a digitação: com o cursor num campo de texto, as teclas
voltam a ser do campo. O slide fora de cena fica `inert`, então nada nele recebe foco ou
clique. O disco só dá a sua volta de chegada quando a roda entra em cena, não escondido
atrás da abertura.

## Os dois modos da roda

**Decifrar** (modo principal)

- A mensagem recebida aparece em glifos, sem nenhuma letra à mostra.
- Girando o anel — arrastando, pelas setas do teclado ou pelos botões — a leitura se
  atualiza a cada passo, ao vivo.
- Quando a leitura bate com o texto original, o campo fica verde e informa qual era a chave.
- **Outra mensagem** sorteia uma nova frase com chave aleatória.
- **Digitar glifos do papel** abre o teclado de símbolos, para transcrever um bilhete físico.
- **Entregar a chave** gira o disco direto para a resposta, quando a turma desistir.
- Tocar num glifo da mensagem acende no disco a letra com que ele está alinhado.

**Criar mensagem** (para preparar a atividade)

- Escreva em português, escolha a chave e veja a mensagem sair em símbolos.
- **Mandar para a turma decifrar** joga a mensagem no modo Decifrar, com o disco zerado.
- **Copiar link do desafio** gera uma URL com a mensagem embutida (`#d=…`); quem abrir
  cai direto no desafio, disco na posição 0.

## A janela do A

As duas marcas ficam paradas no **A**: uma por fora do alfabeto, apontando para baixo,
outra por dentro, apontando para cima, e uma janela azul liga as duas atravessando os dois
anéis. O glifo emoldurado ali é o **A do código** — a ponta do fio para quem vai decifrar:
acha-se esse símbolo na mensagem e o resto vem atrás. O painel repete o par por extenso
("A = ⟨glifo⟩"), e ele se refaz a cada passo do disco.

## Movimento

Pensado para rodar numa TV, à frente da turma:

- **Giro conduzido** — "Entregar a chave" e "Sortear chave" não pulam para a posição: o
  anel roda de verdade, varrendo as casas uma a uma e desacelerando na chegada, com a
  leitura embaralhando junto. O veredito só aparece quando o disco assenta.
- **Volta de embaralho** — cada mensagem nova entra com uma volta completa do anel,
  enquanto os glifos surgem em cascata.
- **Revelação letra a letra** — no instante do acerto o texto se refaz da esquerda para a
  direita, virando cada caractere.
- **Comemoração** — um halo pulsa em torno do disco e uma luz dá a volta pelo alfabeto.
- Interromper um giro pelo arrasto ou pelos botões congela o anel onde ele está, sem
  desfazer as voltas de trás para frente.
- Tudo isso desliga sob `prefers-reduced-motion`.

## Estrutura

```
index.html   # a aplicação inteira (HTML + CSS + JS)
```

Os glifos são gerados por código: uma haste vertical combinada com um subconjunto de
ramos, com máscaras escolhidas para que os 26 símbolos sejam distintos. Acentos são
reduzidos à letra sem acento; espaços e pontuação atravessam a cifra intactos.

## Acessibilidade e aparência

- No celular a ordem é leitura → disco → controles: o texto decifrado fica sempre à vista
  de quem está girando. No desktop, disco à esquerda e painel à direita.
- Em TV e projetor (1366×768, 1920×1080, 2560×1440) os dois slides cabem inteiros sem
  rolagem; em telas menores o slide rola por dentro, sem quebrar a apresentação.
- Tema claro/escuro automático (`prefers-color-scheme`), com suporte a `data-theme` no
  elemento raiz.
- Respeita `prefers-reduced-motion`, desligando as animações.
- Disco navegável por teclado e com rótulos ARIA; leitura e avisos em regiões `aria-live`.
- Paleta institucional Marista (azul `#0E3B5E` e azul-claro `#0BAEF8`).
