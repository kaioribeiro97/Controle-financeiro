# Meus Cartões · Controle Financeiro

Aplicação web para controlar cartões de crédito, receitas, despesas, contas fixas, gastos divididos com outras pessoas e vaquinhas em grupo.

É um único arquivo (`index.html`), sem etapa de build, que usa o **Firebase** para login e para guardar os dados. Funciona no computador e no celular, com tema claro e escuro.

---

## Funcionalidades

### Dashboard
- Saldo, receitas, despesas e valor comprometido do mês, com comparação ao mês anterior e taxa de poupança.
- **Alertas**: cartão perto do limite, categoria perto do orçamento e despesas maiores que as receitas.
- **Lembretes**: fechamento e vencimento das faturas, contas a pagar nos próximos dias, valores a receber e prazos de vaquinhas.
- Gráfico de receitas x despesas dos últimos 6 meses.
- **Próximas faturas**: quanto dos próximos 6 meses já está comprometido com parcelas e assinaturas.
- Gastos por categoria, orçamentos, limite dos cartões e vaquinhas ativas.

### Lançamentos
- Tudo que entrou e saiu no mês, numa única tabela.
- Filtros: receitas, despesas, cartão, pendentes e por categoria, além da busca no topo da página.

### Cartões
- Fatura do mês de cada cartão, com parcelas, limite disponível e datas de fechamento e vencimento.
- Botão para marcar a fatura como paga.
- A fatura de cada compra é calculada pelo dia de fechamento do cartão.

### Recorrentes
- Contas e assinaturas fixas que se repetem sozinhas todo mês. Podem ir para um cartão ou ser pagas por Pix, débito ou boleto.
- Resumo das despesas fixas do mês e do custo anual delas.

### Pessoas
- Lista compacta de quem usou seus cartões: quanto deve, quanto já pagou e quanto falta.
- Clique numa pessoa para ver os detalhes: compras, pagamentos e o **saldo acumulado** dos meses anteriores.
- Botões para quitar tudo, registrar um pagamento parcial e copiar uma mensagem de cobrança.

### Vaquinhas
- Crie uma vaquinha com título, descrição, meta, prazo e valor já gasto.
- Informe **o nome e o valor de cada participante**. Valores em branco usam o valor padrão. Também dá para colar uma lista (`Ana 20`, `Bruno - 35,50`…) ou dividir a meta igualmente.
- Uma caixinha ao lado de cada nome marca quem pagou e guarda a data do pagamento.
- Filtros Todos / Pendentes / Pagos e busca por nome.
- "Copiar cobrança" gera uma mensagem pronta para o WhatsApp com quem falta pagar.
- Dá para encerrar e reabrir uma vaquinha.

### Configurações
- Cartões: nome, dia de fechamento, dia de vencimento e limite.
- Orçamento mensal por categoria.
- Tema automático, claro ou escuro.
- Exportação em **CSV**, que abre no Excel, e **backup completo em JSON**.

---

## Como usar

1. Acesse o site e entre com seu e-mail e senha. Se esquecer a senha, use "Esqueci minha senha".
2. Em **Config.**, cadastre seus cartões com os dias de fechamento e vencimento e o limite.
3. Use **Novo lançamento** para registrar:
   - **Compra no cartão**: valor total, número de parcelas e quanto cada pessoa usou. Use `Eu` para a sua parte.
   - **Despesa** ou **Receita**: Pix, débito, dinheiro, salário etc.
   - **Recorrente**: conta ou assinatura que se repete todo mês.
4. Use as setas ao lado do mês para navegar entre os meses.

---

## Configuração do Firebase

O projeto usa **Firebase Authentication** (e-mail/senha) e o banco **Cloud Firestore**. A configuração do projeto fica no `index.html`, no objeto `firebaseConfig`.

### Criar usuário
No console do Firebase, abra **Authentication → Users → Add user** e crie o login com e-mail e senha.

### Regras do Firestore
Em **Firestore Database → Regras**, use:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

Assim cada usuário só lê e grava os próprios dados.

### Estrutura dos dados

```
users/{uid}/
├── purchases/      compras no cartão (parcelas e divisão entre pessoas)
├── tx/             receitas e despesas avulsas
├── recs/           contas e assinaturas recorrentes
├── pays/           pagamentos recebidos de pessoas
├── vaqs/           vaquinhas e seus participantes
└── config/
    ├── cards       cartões, fechamento, vencimento e limite
    ├── paid        faturas e recorrentes marcadas como pagas
    └── budgets     orçamento por categoria
```

---

## Publicação

O site é estático. Basta servir o `index.html`, por exemplo pelo **GitHub Pages** (Settings → Pages → branch `main`). Toda alteração enviada para a `main` é publicada automaticamente em alguns minutos.

Para testar no computador, abra o `index.html` no navegador ou rode um servidor simples:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

---

## Tecnologias

- HTML, CSS e JavaScript puro, sem frameworks.
- Firebase Authentication e Cloud Firestore (SDK 10, carregado por CDN).
- Fonte Inter (Google Fonts).
