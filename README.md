# opengov.pt

A página de [opengov.pt](https://opengov.pt): diz o que o projeto é e mostra os seus projetos.

## Como é feita

Uma página, `index.html`, uma folha de estilos, `style.css`, e as imagens em `img/`. Não há passo de
construção, não há JavaScript, e a página não carrega nada de outro sítio: a política no cimo de
`index.html` proíbe-o, e o tipo de letra e as imagens vêm deste repositório. O GitHub Pages serve o ramo
`main` tal como está.

A página diz pouco e mostra muito: a ideia em três imagens (hoje, com uma interface aberta, para todos),
os projetos, e três regras. O pormenor de cada projeto está no seu repositório.

Para a ver no seu computador, abra `index.html` no navegador.

## Acrescentar um projeto

Em `index.html`, copie um `<li class="project-card">` na lista `projects-list` (e o cartão espelho correspondente em `<div class="project-card">` nas duas faixas `projects-track` de `projects-marquee`, com `tabindex="-1"` nas ligações e `<p class="project-title">` em vez de `<h3>`, para manter a galeria contínua sem duplicar paragens de teclado ou leitores de ecrã) e mude a imagem, o nome, o estado, a frase, a linha de resumo (`.meta`) e as ligações (`class="btn primary"` para descarregar e `class="btn secondary"` para o código, com `aria-label` descritivo). Os estados são dois: `ready` (Disponível) e `building` (Em desenvolvimento). Um projeto entra na lista quando o seu repositório existe. A galeria contínua pressupõe pelo menos 4 projetos (para preencher a largura de `82rem` sem lacunas) e usa uma duração fixa de `38s` em `style.css` (ajustável ao ritmo desejado quando a lista crescer).

A imagem do projeto é um SVG quadrado em `img/`, com o nome do projeto, desenhado como os restantes.

## O aspeto

O tipo de letra (Noto Sans) e o azul são os que os sítios públicos portugueses usam, para a página ser
familiar a quem os conhece. O resto é do projeto, e há três regras:

- A primeira linha da página diz que este não é um sítio do Estado. Fica sempre lá.
- Nada do Estado entra aqui: nem o logótipo do gov.pt, nem o escudo, nem a esfera armilar.
- As cores estão no cimo de `style.css`, cada uma com o seu uso. O texto tem contraste de 4,5 para 1 ou
  mais sobre o seu fundo.

As imagens são SVG escritos à mão, só com essas cores: formas simples, sem texto dentro. São decoração
(`alt=""`): o que cada uma mostra está escrito ao lado.

## Licenças

O código e as imagens de `img/`, desenhadas para este projeto, estão sob a licença Apache-2.0
([LICENSE](LICENSE)). O tipo de letra Noto Sans está sob a SIL Open Font License 1.1
([fonts/OFL.txt](fonts/OFL.txt)); o ficheiro é o subconjunto latino de `@fontsource-variable/noto-sans`
5.2.10.

Projeto comunitário, sem ligação ao Governo nem às entidades que operam os sistemas.
