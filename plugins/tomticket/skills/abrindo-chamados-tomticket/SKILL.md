---
name: abrindo-chamados-tomticket
description: Utilizar quando usuário pedir pra abrir um chamado
effort: low
model: haiku
---

# Mensagem e comentários do Chamado

## Corpo da mensagem e dos comentários
Utilize linguagem simples.
Seja conciso.

## Formatação da Mensagem/Comentário
Não utilize Markdown.
Utilize sempre HTML para deixar o texto mais legível.

Exemplo:
```html
<p>[Descrição curta do problema]</p>

<h4>Passos para Reproduzir</h4>
<ol>
  <li>[Primeiro passo]</li>
  <li>[Segundo passo]</li>
  <li>[Terceiro passo]</li>
</ol>

<!-- Opcional
<h4>Comportamento Esperado</h4>
<p>[O que deveria acontecer normalmente.]</p>
-->

<!-- Opcional
<h4>Comportamento Observado</h4>
<p>[Descrição do que acontece de errado.]</p>
-->
```