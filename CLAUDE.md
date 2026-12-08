# Afiliadas Yasmin Beauty: página do programa no BixGrow

Este repositório guarda a página de apresentação do programa de afiliadas da Yasmin Beauty, publicada como seção customizada no portal BixGrow (yasminbeautystore.bixgrow.com). A referência visual aprovada é a **versão 7.5** do canvas de design (cópia em `referencia/v7-5-canvas.dc.html`).

## Regras de implementação (não negociáveis)

- **Só HTML + CSS.** Nada de JavaScript nos componentes. Animações com `@keyframes`, interações com `:hover`, `:focus-visible`, `<details>` ou `:checked`.
- **Imagens e SVGs só por URL do CDN da Shopify** (`https://cdn.shopify.com/s/files/1/0798/8015/9552/files/...`). Nada de `data:`, arquivo local ou outro host. Ícones simples podem ser SVG inline.
- **Não alterar `style.css`**: ele espelha o CSS global do BixGrow. Todo estilo novo vai em `hero.css` (ou num arquivo da seção) e é colado no campo de CSS customizado do BixGrow.
- **Seletores planos, sem aninhamento (`&`)**, para funcionar em Safari mais antigo.
- **Prefixo `yb-`** em todas as classes novas, para não colidir com o tema do BixGrow.
- **`@import` de fontes na primeira linha do CSS**: o navegador ignora `@import` depois de outras regras.
- **Qualidade mínima:** responsivo até 360px, foco visível (`:focus-visible`), `prefers-reduced-motion` desliga toda animação, contraste AA (texto secundário nunca mais claro que `#6B6964` sobre branco).

## Tokens (tirados do tema publicado da loja)

| Token | Valor | Uso |
| --- | --- | --- |
| Branco | `#FFFFFF` | Fundo principal |
| Névoa | `#F6F6F6` | Seções alternadas |
| Rodapé | `#F3F3F3` | Rodapé e fim do degradê final |
| Linha | `#E5E3E4` / `#DCDADB` | Divisórias de 1px (a segunda sobre névoa) |
| Texto secundário | `#4A4843` / `#6B6964` | Corpo / legendas e rótulos |
| Tinta | `#201F1A` | Texto, botão principal |
| Degradê final | `linear-gradient(180deg, #000 0%, #000 72%, #868080 86%, #F3F3F3 100%)` | Chamada final (vem de um esquema de cor do tema) |

- **Monocromático:** a interface não usa cor. Quem colore a página são as fotos.
- **Botões:** pílula, `border-radius: 40px`, 1px de borda, caixa-alta com `letter-spacing: .12em`. Principal: fundo `#201F1A`, texto branco.
- **Fotos e campos:** cantos retos (`border-radius: 0`), como no tema.

## Tipografia

- **Texto e títulos:** Brown Pro (Adobe Fonts, kit `ywf8cmp` do tema). Confirmar se o kit libera o domínio do BixGrow; se não liberar, usar **Albert Sans** (Google Fonts), a substituta do canvas.
- **Ênfase:** Instrument Serif itálico 400, sempre no fim do título: "Como *funciona*", "Sereias que *já indicam*", "Vem ser *afiliada Yasmin Beauty.*"
- **Títulos de seção:** peso 200, `clamp(36px, 3.6vw, 52px)`, `letter-spacing: -.015em`.
- **Corpo:** peso 300, 18px, `line-height: 1.6`.
- **Rótulos (eyebrow):** 13px, peso 400, caixa-alta, `letter-spacing: .14em`, cor `#6B6964`.

## Seções da página (ordem da V7.5)

1. **Cabeçalho:** marca + "afiliadas" em itálico, selo "Inscrições abertas" com ponto, link "Entrar" e botão "Quero ser afiliada".
2. **Hero:** "Espalhe o perfume, *colha a comissão.*", texto curto, botão + link "Já sou afiliada, entrar". À direita, a foto em arco da Yasmin com o Sexy Crush (`yasmin-arch--2.webp`, fundo transparente).
3. **Fatos rápidos:** 3 colunas com linha superior (gratuita, poucos minutos, cada perfil é analisado).
4. **Sereias que já indicam:** duas faixas em marquee, a primeira para a esquerda e a segunda para a direita, pausando no hover. Componente pronto em `componentes/sereias-marquee.html` + `.css`.
5. **Como funciona:** 3 passos ligados por um traço fino em SVG inline que se desenha ao carregar (o "rastro").
6. **Como você ganha:** card com a comissão em itálico grande + simulador + 3 fichas (pagamento, forma, mínimo).
   - O simulador da V7.5 usa JavaScript. Como aqui é só CSS, trocar por um exemplo fixo ("R$ 1.000 em vendas → R$ 100 de comissão") ou por botões de valor feitos com `:checked`. Manter o aviso: "Simulação. Não é uma promessa de ganhos."
7. **Seu painel:** ilustração do painel marcada como "Exemplo ilustrativo" + lista do que a afiliada acompanha.
8. **O que você indica:** 3 cards de produto (Afrodite, Afrodite Mystic Garden, Body Splashes) com nome em itálico.
9. **Perguntas rápidas:** respostas sempre visíveis, em 2 colunas.
10. **Chamada final** no degradê preto → névoa + **rodapé** com o selo "Inscrições abertas".

## Conteúdo: o que não inventar

- **Placeholders em aberto** (aparecem como `[...]`): prazo de resposta, periodicidade/forma/valor mínimo de pagamento, regra CPF/CNPJ, critérios de participação, nº de afiliadas. Não preencher com suposições.
- **Comissão:** 10% (vem da página atual do BixGrow). Confirmar antes de publicar.
- **Yasmin Brunet é pessoa real:** não inventar falas. Frase liberada, do Sobre nós do site: "Só lanço o que eu mesma usaria e pagaria."
- **Fotos de afiliadas** só com autorização de uso de imagem. Sem nomes ou @ fictícios em produção.
- **Grafia:** "Yasmin Beauty" (duas palavras), "Afrodite Mystic Garden", "Afrodite Sexy Crush", "Body Splashes", "Vanilla Waves", "Sex on The Beach".
- **Claims:** não prometer duração/fixação, nem ganhos. Contato oficial: suporte@yasminbeauty.com.br.
