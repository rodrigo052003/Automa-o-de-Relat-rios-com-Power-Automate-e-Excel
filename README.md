# Automação de Relatórios (Power Automate + Excel)

## Sobre o Projeto
Este projeto automatiza a coleta e consolidação de dados de uma planilha Excel e envia relatórios por e-mail automaticamente. Ele reduz o trabalho manual e melhora a eficiência operacional.

## Funcionalidades
- Lê dados de uma planilha Excel armazenada no OneDrive ou SharePoint.
- Consolida informações importantes.
- Gera relatório diário.
- Envia o relatório automaticamente por e-mail.

## Tecnologias
- Power Automate
- Excel
- Outlook/Exchange

## Como Usar
1. Abra o Power Automate e crie um novo **Fluxo Agendado**.
2. Conecte o fluxo ao arquivo `Vendas.xlsx`.
3. Use a ação **Listar linhas presentes em uma tabela** para puxar os dados.
4. Utilize **Aplicar a cada** para consolidar os dados.
5. Configure a ação **Enviar um e-mail (V2)** com destinatário, assunto e corpo.
6. Salve e teste o fluxo.

> Observação: A planilha `Vendas.xlsx` contém dados fictícios para teste.
