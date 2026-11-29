# AJP Backoffice

Sistema interno da loja **AJP Phone**, de uso exclusivo da equipe (os clientes não têm acesso).
Protótipo em uma única página (`index.html`), sem instalação: basta abrir o arquivo no navegador do computador ou do celular.

## Módulos

| Módulo | O que faz |
|---|---|
| **Agenda** | Agenda do dia por funcionário (Fernando e Milene). Agendar, editar, marcar Atendido/Faltou e **Iniciar atendimento**, que abre a venda com os dados do cliente. |
| **Cotação** | Proposta de upgrade: aparelho do cliente (modelo, capacidade, caixa, bateria, valor da troca) + iPhone novo do catálogo. Gera a mensagem "Upgrade Exclusivo" pronta para copiar ou abrir no WhatsApp, guarda o histórico e converte em venda quando o cliente aceita. |
| **Vendas** | Monta a venda com produtos do catálogo, troca do aparelho usado, descontos (R$ ou %) e parcelamento no cartão com as taxas da maquininha. Salva rascunho automaticamente. |
| **Catálogo** | Vitrine com foto, preço Pix e 12x sem juros. Botão para copiar o texto pronto para o WhatsApp. |
| **Precificação** | Altera preços, cadastra, edita, inativa e exclui produtos. O Catálogo e as Vendas atualizam na hora. |
| **Comissões** | Conta corrente mensal por funcionário, com lançamentos manuais. |

## Acessos

- **Fernando** (proprietário): acesso total, incluindo taxas da maquininha e lançamento de comissões.
- **Milene** (vendedora): Agenda, Vendas, Catálogo, Precificação e o próprio extrato de comissões.
- Cada um cria um PIN de 4 dígitos no primeiro acesso.

## Parcelamento no cartão

Total no cartão = valor residual ÷ (1 − taxa da parcela). As taxas padrão (1x 2,51% … 12x 11,44%) foram conferidas com simulações da maquininha e podem ser editadas pelo Fernando em Vendas → Editar taxas.

## Celular

Layout adaptado para celular: barra de navegação inferior, barra fixa com o total da venda e janelas em formato de "folha" de baixo para cima. No iPhone dá para usar "Adicionar à Tela de Início" para abrir como aplicativo.

## Limitações do protótipo

- Os dados ficam salvos **apenas no navegador de cada aparelho** (localStorage). Para Fernando e Milene compartilharem os mesmos dados é preciso conectar um banco de dados.
- O PIN separa as telas de cada um, mas não é uma senha de segurança de verdade.

## Créditos das fotos

Fotos dos aparelhos do Wikimedia Commons: iPhone 15 e iPhone 16 (CC BY-SA 4.0), iPhone 17, 17 Pro e 17 Pro Max (CC0). Links no rodapé do Catálogo.
