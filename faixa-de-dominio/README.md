# Portal da Faixa de Domínio: protótipo

Protótipo da página de faixa de domínio da Concessionária 116 Sertões S.A. (BR-116/BA/PE e BR-324/BA).

Página de demonstração: https://gen116sertoes.github.io/cbim-116-r02/faixa-de-dominio/

## O que é

Página estática (HTML, CSS e JavaScript puros, sem framework) para integração ao site institucional `116sertoes.com`. Mostra o processo de autorização de acessos, redes e publicidade na faixa de domínio, calcula o preço da análise e traz os formulários de pedido e de resposta a pendência.

## Limites deste protótipo

- Não é o canal oficial. O canal oficial será a página do site institucional.
- O envio de pedidos está desligado. Os formulários não aparecem e nenhum dado é enviado.
- Textos, preços e prazos estão em validação e podem mudar.
- A página pede aos buscadores que não a indexem (`noindex`).

## Conteúdo

| Arquivo ou pasta | Função |
|---|---|
| `index.html` | Página. |
| `faixa-de-dominio.css` | Visual. Todas as classes começam com `.fxd-`. |
| `faixa-de-dominio.js` | Lógica, em um arquivo só, com cópia dos dados. |
| `dados/` | Preços, documentos, trecho e glossário. |
| `fontes/`, `img/`, `docs/` | Fontes, imagens e Guia do Interessado. |

O código-fonte dos módulos, os testes e os roteiros de automação ficam na biblioteca interna da Engenharia.

## Contato

Gerência de Engenharia, faixadedominio@116sertoes.com.
