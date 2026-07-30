# Disco de César

Disco de César interativo para a oficina de criptografia do Colégio Marista.

Página única, sem dependências: basta abrir `index.html` no navegador.

## A ideia da oficina

O caminho é o da **decifração**: primeiro chega a mensagem em símbolos, depois vem a
tradução. A turma não sabe a chave — gira o disco passo a passo e observa a leitura se
refazer embaixo, até que os rabiscos virem português. Achar a posição certa *é* decifrar.

## Os dois modos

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

## Estrutura

```
index.html   # a aplicação inteira (HTML + CSS + JS)
```

Os glifos são gerados por código: uma haste vertical combinada com um subconjunto de
ramos, com máscaras escolhidas para que os 26 símbolos sejam distintos. Acentos são
reduzidos à letra sem acento; espaços e pontuação atravessam a cifra intactos.

## Acessibilidade e aparência

- Tema claro/escuro automático (`prefers-color-scheme`), com suporte a `data-theme` no
  elemento raiz.
- Respeita `prefers-reduced-motion`, desligando as animações.
- Disco navegável por teclado e com rótulos ARIA; leitura e avisos em regiões `aria-live`.
- Paleta institucional Marista (azul `#0E3B5E` e azul-claro `#0BAEF8`).
