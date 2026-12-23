# Marezia, loja de carros (demonstração)

Site estático de uma loja fictícia de carros usados. HTML, CSS e JavaScript puros, sem instalação nem etapa de build.

## Para o Claude da outra conta

Cole isto junto com o arquivo .zip:

> Publique este projeto na minha Vercel como um **projeto novo** chamado `marezia-demo`. Não altere nem substitua nenhum projeto que já existe. É um site estático: a raiz tem o `index.html`, sem framework, sem comando de build e sem variáveis de ambiente. Depois de publicar, abra o endereço, confira se as fotos carregam e me mande o link.

## O que há em cada pasta

| Caminho | Conteúdo |
|---|---|
| `index.html` | Textos, carros e estrutura |
| `site.css` | Estilos da loja, da compra e do painel |
| `site.js` | Funcionamento do site e do painel do dono |
| `og.jpg` | Imagem que aparece ao mandar o link no WhatsApp |
| `carros/`, `fotos/`, `fontes/` | Carros recortados, fotos e letra Saira |
| `photoswipe/` | Galeria em tela cheia com zoom (PhotoSwipe, licença MIT) |
| `offline/marezia-offline.html` | O site em um arquivo só, para mostrar sem internet. Não vai para a Vercel |

## Mostrar para um lojista

Mande o link já com o nome da loja dele: `?loja=Nome da Loja&cor=0f5c8c&zap=5581900000000`.
Cores aceitas: `d8421f`, `0f5c8c`, `14684a`, `8c1f35`, `5b3a8a`, `3d4247`. O botão "Copiar link com esta marca", em Painel, Minha loja, monta o link sozinho.

## Área do lojista

Fica fora da página de compra. Entra pelo ícone de loja no topo ou pelo link do rodapé, ou direto por estes endereços:

- `/#lojista`: prévia do site com o nome e a cor da loja, resumo do painel e o seu WhatsApp.
- `/#painel`: abre o painel do dono direto.

## Onde mudar cada coisa

| O que mudar | Onde |
|---|---|
| Seu WhatsApp de vendedor | `VENDEDOR` no começo do `site.js`. É o número do botão "Quero para a minha loja" |
| Nome, cor, WhatsApp e endereço da loja | Painel do dono, Minha loja |
| Cadastrar, editar e apagar carro, com fotos | Painel do dono, Estoque, Cadastrar carro |
| Valor do sinal e prazo da reserva | Painel do dono, Minha loja. O carro só fica reservado depois de "Recebi o sinal" |
| Preço e situação dos carros | Painel do dono, Estoque |
| Entrada mínima, juros e tarifas | `MIN`, `TX` e `CU` no começo do `site.js`. Os textos com 1,97% e 20% ficam no `index.html` |
| Versão, ano, motor, final da placa, itens e dias no pátio | `EX` no `site.js` (são dados de exemplo) |
| Dados e fotos dos carros | Cada `<article class="cd">` do `index.html` |

## Como a parcela é calculada

1. Valor do carro menos a entrada, mais cadastro, avaliação, registro e seguro opcional.
2. IOF de pessoa física: 0,38% fixos mais 0,0082% ao dia sobre o principal de cada parcela, até 365 dias.
3. Tabela Price sobre o total financiado.
4. CET: a taxa que iguala as parcelas ao valor que faltava pagar do carro.

Exemplo para conferir: HB20 de R$ 84.900, entrada de R$ 25.000, 48x a 1,97% ao mês dá R$ 2.074 por mês, IOF de R$ 2.013 e CET de 2,30% ao mês (31,36% ao ano).

Fontes: juros da série 25471 do Banco Central (outubro de 2026); IOF do Decreto 6.306/2007; cadastro e avaliação de tarifas publicadas por bancos em 2026. O registro do contrato (R$ 400) é estimativa, não foi confirmado para Pernambuco.

## O que ainda é demonstração

- Loja, preços, quilometragens, itens, dias no pátio e clientes marcados como exemplo são fictícios.
- Tudo fica salvo no navegador de quem usa (`localStorage`, chave `marezia2`; carros cadastrados e fotos, no IndexedDB `marezia-carros`). Pedidos, preços e etapas **não passam de um aparelho para outro**.
- O painel abre sem senha.
- Para uma loja real, faltam: banco de dados, login do dono, fotos guardadas no servidor e aviso de pedido novo.

## Créditos que precisam continuar no site

Fotos: Autosdeprimera, no Wikimedia Commons, licença CC BY 3.0, recortadas e com placas cobertas. A lista está no rodapé e não pode ser retirada enquanto essas fotos forem usadas.
