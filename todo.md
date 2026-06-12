# TechStore Solutions - TODO

## Autenticação
- [x] Implementar tela de login com validação de email e senha
- [x] Implementar tela de cadastro de usuário
- [x] Configurar sessão autenticada com cookies
- [x] Proteger rotas autenticadas

## Dashboard
- [x] Criar card de total de produtos
- [x] Criar card de total de clientes
- [x] Criar card de total de vendas
- [x] Criar card de faturamento total
- [x] Implementar gráfico de vendas mensais (Chart.js ou Recharts)
- [x] Exibir lista de produtos com estoque baixo (< 5 unidades)
- [x] Adicionar alertas visuais para estoque baixo

## Gerenciamento de Produtos
- [x] Criar formulário de cadastro de produtos
- [x] Implementar listagem de produtos em tabela
- [x] Criar funcionalidade de edição de produtos
- [x] Criar funcionalidade de exclusão de produtos
- [x] Adicionar campos: nome, categoria, preço, estoque
- [x] Validar dados de entrada
- [x] Exibir status de estoque com badges coloridas

## Gerenciamento de Clientes
- [x] Criar formulário de cadastro de clientes
- [x] Implementar listagem de clientes em tabela
- [x] Criar funcionalidade de edição de clientes
- [x] Criar funcionalidade de exclusão de clientes
- [x] Adicionar campos: nome, email, telefone, CPF
- [x] Implementar busca por nome ou CPF
- [x] Validar dados de entrada

## Registro de Vendas
- [x] Criar formulário de nova venda
- [x] Implementar seleção de cliente (dropdown)
- [x] Implementar seleção de produto (dropdown)
- [x] Adicionar campo de quantidade
- [x] Calcular valor total automaticamente
- [x] Atualizar estoque automaticamente ao registrar venda
- [x] Validar estoque disponível antes de registrar
- [x] Implementar histórico de vendas em tabela
- [x] Exibir informações de data, cliente, produto, quantidade e valor

## Layout e Design
- [x] Criar sidebar lateral com navegação
- [x] Criar navbar superior com informações do usuário
- [x] Implementar tema em tons de azul escuro
- [x] Adicionar cards com sombra e espaçamento
- [x] Criar tabelas modernas e responsivas
- [x] Implementar responsividade para celular
- [x] Adicionar ícones nas páginas

## Banco de Dados
- [x] Criar tabela de usuários
- [x] Criar tabela de produtos
- [x] Criar tabela de clientes
- [x] Criar tabela de vendas
- [x] Configurar relacionamentos entre tabelas
- [x] Adicionar índices para performance

## Melhorias de Segurança e Performance
- [x] Converter procedimentos públicos de leitura para `protectedProcedure`
- [x] Implementar validação de estoque no backend (não apenas frontend)
- [x] Fazer venda + atualização de estoque como operação atômica no backend
- [x] Adicionar índices de performance no schema para campos de busca

## Dados Reais
- [x] Gerar dados reais de vendas mensais no backend
- [x] Alimentar o gráfico do dashboard com dados reais do banco

## Testes e Validação
- [x] Testar fluxo de login e cadastro
- [x] Testar CRUD de produtos
- [x] Testar CRUD de clientes
- [x] Testar registro de vendas e atualização de estoque
- [x] Testar busca de clientes
- [x] Validar responsividade em diferentes dispositivos
- [x] Testar alertas de estoque baixo

## Deploy
- [x] Preparar projeto para produção
- [x] Configurar variáveis de ambiente
- [x] Fazer checkpoint do projeto
- [x] Publicar no Render com domínio neutro
- [x] Validar funcionamento em produção
