# Barbearia Modelo: gestão financeira e agendamento online

App (PWA) para o dono de uma barbearia controlar o caixa pelo celular e receber agendamentos dos clientes por um link.

> **Versão de demonstração.** Este repositório é uma cópia de um sistema real que desenvolvi para um cliente, com a marca trocada e **sem ligação com o banco de dados**. Os dados de exemplo são fictícios e tudo o que você digitar fica só no seu navegador.

![Barbearia Modelo](print.png)

**[Abrir o app do barbeiro](https://edsonrafaeldossantos10-oss.github.io/portfolio-barbearia/)** · **[Abrir a tela de agendamento do cliente](https://edsonrafaeldossantos10-oss.github.io/portfolio-barbearia/agendar.html)**

Para testar o app do barbeiro: crie uma conta com qualquer e-mail (ela só existe no seu navegador) e toque em **"Ver como fica com dados de exemplo"**. Depois experimente o botão **"Lançar por voz"** (precisa de internet e da permissão do microfone; sem microfone, dá para digitar a frase).

---

## O problema

O barbeiro trabalha sozinho, com as mãos ocupadas, e anotava atendimentos e despesas no caderno. No fim do mês ele não sabia quanto tinha faturado, quanto tinha gastado nem qual serviço dava mais retorno. Os clientes marcavam horário por mensagem, um de cada vez.

## A solução

**App do barbeiro (instalável no celular, funciona sem internet):**
- Registro de atendimento e de despesa em poucos toques.
- **Lançamento por voz:** o barbeiro fala "fiz dois cortes de 40 no pix e uma barba de 30 no dinheiro, paguei 120 de energia" e o app separa entradas e saídas, itens, quantidades, valores e pagamento. Ele confere a lista e salva.
- **Fotos dos cortes:** galeria com os trabalhos feitos, por serviço, com botão de compartilhar.
- Resultado do período (faturamento menos despesas), comparação com o mês anterior, ticket médio e atendimentos.
- Histórico, relatórios e cadastro de serviços e produtos.
- PIN rápido para abrir o app e backup dos dados.

**Agendamento online (link para o cliente):**
- O cliente escolhe o serviço, o dia e o horário livre e confirma com nome e WhatsApp.
- O pedido chega na agenda do barbeiro, que confirma, remarca ou cancela.

## Como foi feito

| Parte | Tecnologia |
|---|---|
| App | HTML, CSS e JavaScript puro, sem framework, PWA com service worker (funciona offline) |
| Voz | Web Speech API do navegador para transcrever e um interpretador próprio em português (`voz.js`), sem serviço pago |
| Fotos | Reduzidas no aparelho e guardadas em IndexedDB (`cortes.js`) |
| Dados no aparelho | localStorage com fila de sincronização, para não perder nada sem internet |
| Banco na versão real | Supabase (PostgreSQL) com Row Level Security: cada barbearia só enxerga os próprios dados |
| Agendamento | Página pública separada, que chama funções do banco (RPC) sem expor as tabelas |
| Hospedagem | GitHub Pages |

### O que mudou nesta demonstração

- O app roda em **modo local**: sem banco de dados e sem login real.
- As fotos da galeria de exemplo são de banco de imagens.
- A tela de agendamento responde com **horários fictícios** e não grava nenhum pedido.
- As chaves de armazenamento e o cache do service worker têm nomes próprios, para não interferir em outros apps no mesmo endereço.

## Autor

**Edson Rafael dos Santos**, analista de dados e desenvolvedor de apps, com experiência em logística e transporte rodoviário de cargas.
