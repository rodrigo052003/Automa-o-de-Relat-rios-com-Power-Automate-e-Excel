# Guia de Configuração

1. Faça login no [Power Automate](https://flow.microsoft.com/).
2. Clique em **Criar → Fluxo Agendado**.
3. Configure a frequência de execução (ex.: diário às 18h).
4. Adicione a ação **Listar linhas presentes em uma tabela** e selecione o arquivo `Vendas.xlsx`.
5. Use **Aplicar a cada** para percorrer os dados e gerar um resumo.
6. Adicione a ação **Enviar um e-mail (V2)**:
   - Para: seuemail@exemplo.com
   - Assunto: Relatório Diário de Vendas
   - Corpo: insira o conteúdo consolidado ou anexe arquivo PDF (opcional).
7. Salve e teste o fluxo.
