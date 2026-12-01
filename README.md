# AJP Backoffice

Sistema interno da loja **AJP Phone**, de uso exclusivo da equipe (os clientes não têm acesso).
Página única (`index.html`), sem instalação: abre no navegador do computador ou do celular.

## Acesso

- Acesso único da **Milene**, com acesso master a tudo. PIN de 4 dígitos criado no primeiro acesso.
- Depois da animação da logo aparece "Bem-vinda, Milene!" com uma frase do dia (salmo/versículo ou frase de motivação) que muda todo dia.
- Fernando continua aparecendo na Agenda e nas Comissões como funcionário, mas não tem mais login.

## Módulos

| Módulo | O que faz |
|---|---|
| **Agenda** | Agenda do dia por funcionário. Agendar, editar, marcar Atendido/Faltou e **Iniciar atendimento**, que abre a venda com os dados do cliente. |
| **Cotação** | Proposta de upgrade com troca. Gera a mensagem "Upgrade Exclusivo" para WhatsApp. O valor no cartão sai como **R$ XXXX,XX** até ser preenchido com o valor da maquininha. Converte em venda. |
| **Vendas** | Produtos (Todos, iPhone, Acessórios, Outros), campo de **observação** em cada item, troca, descontos e pagamento em uma ou **duas formas**. Juros do cartão calculados na maquininha. iPhone até 12x; venda só de acessórios até 10x. |
| **Catálogo** | iPhones com foto e preços; acessórios em lista por grupo. Copia texto para o WhatsApp. |
| **Precificação** | iPhone, Acessórios e Outros. Acessórios por grupo: **X-One** (uma parte por linha, da 11 à 18, com botão "Editar valores": película frontal = capa, traseira = câmera, kit), **Wiwu**, **MacBook e iPad**, **Apple**. Editar, incluir, inativar e excluir itens; lápis para trocar a foto. |
| **Comissões** | Conta corrente mensal. **7% automático sobre acessórios** ao finalizar a venda (iPhones não entram), com valor editável. Adicionar, editar, anular e excluir. |

## Limitações

- Os dados ficam salvos **apenas no navegador de cada aparelho** (localStorage). Para compartilhar dados entre aparelhos é preciso conectar um banco de dados.
- O PIN separa o acesso na tela, mas não é uma senha de segurança de verdade.

## Créditos das fotos

Fotos dos aparelhos do Wikimedia Commons: iPhone 15 e iPhone 16 (CC BY-SA 4.0), iPhone 17, 17 Pro e 17 Pro Max (CC0). Links no rodapé do Catálogo.
