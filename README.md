# Roda de Cifra

Roda de cifra interativa (cifra de César) para atividade de criptografia do Colégio Marista.

Página única, sem dependências: basta abrir `index.html` no navegador.

## O que faz

- **Disco girável** — anel externo com as letras A–Z e anel interno com 26 glifos. Gire arrastando com o mouse/dedo, pelas setas do teclado ou pelos botões do painel.
- **Chave** — a posição da roda (0 a 25 passos). Há também um botão para sortear uma chave.
- **Cifrar** — converte a mensagem digitada em glifos, animando o caminho de cada letra no disco. Acentos são reduzidos à letra sem acento; espaços e pontuação passam intactos.
- **Decifrar** — teclado de glifos para montar a mensagem recebida e ler o texto correspondente.
- **Copiar em letras** — copia o resultado como texto.

## Estrutura

```
index.html   # a aplicação inteira (HTML + CSS + JS)
```

Os glifos são gerados por código: uma haste vertical combinada com um subconjunto de ramos, com máscaras escolhidas para que os 26 símbolos sejam distintos.

## Acessibilidade e aparência

- Tema claro/escuro automático (`prefers-color-scheme`), com suporte a `data-theme` no elemento raiz.
- Respeita `prefers-reduced-motion`, desligando as animações.
- Disco navegável por teclado e com rótulos ARIA.
- Paleta institucional Marista (azul `#0E3B5E` e azul-claro `#0BAEF8`).
