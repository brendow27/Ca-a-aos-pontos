# Caça aos Pontos — aplicativo Android

Aplicativo Android offline com interface local (WebView). Os registros ficam no armazenamento local do aplicativo.

## Gerar o APK pelo GitHub

1. Envie **todo o conteúdo desta pasta** para a raiz do repositório GitHub `Ca-a-aos-pontos`, substituindo os arquivos antigos.
2. Abra a aba **Actions** do repositório.
3. Se aparecer uma confirmação para permitir workflows, autorize.
4. Abra o workflow **Gerar APK Android**.
5. Toque em **Run workflow** e confirme.
6. Aguarde ficar verde (Success).
7. Abra a execução concluída e, em **Artifacts**, baixe `Caca-aos-Pontos-APK`.
8. Extraia o ZIP baixado e instale `app-debug.apk` no Android. Se o aparelho pedir, autorize a instalação dessa fonte.

O workflow também executa automaticamente quando há push na branch main ou master.

## Funcionalidades

- Vendas com carrinho e múltiplos produtos, descontos e pagamento parcial.
- Atualização automática de estoque, contas a receber, caixa, cliente e fidelidade.
- Pagamentos adicionais vinculados à venda.
- Cancelamento com reposição de estoque e lançamento do reembolso informado.
- Reposição de estoque com custo médio e saída de caixa.
- Clientes, histórico, cobranças por WhatsApp e dados Pix.
- Despesas, contas a pagar, relatórios, exportação e backup/restauração.

## Dados e segurança

- Funciona offline após instalado; WhatsApp precisa de conexão.
- Dados guardados localmente no aparelho; não há sincronização em nuvem.
- Faça backups frequentes e guarde-os fora do aparelho.
- A versão `debug` é instalável, mas não é uma versão assinada para publicação na Play Store.
- Se desinstalar o app, os dados locais podem ser apagados. Faça backup antes.
