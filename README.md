**Português** · [English](README.en.md)

# Projeto de treino em Git e GitHub

Repositório para praticar Git e GitHub em um ambiente seguro, onde errar faz parte. Não há aplicação aqui: o objetivo é treinar o fluxo de trabalho usado em equipes de desenvolvimento.

## O que praticar

- Clonar e configurar um repositório
- Criar branches e fazer commits claros
- Abrir e revisar pull requests
- Resolver conflitos de merge
- Organizar o trabalho com Issues e Projects

## Antes de começar

Você precisa do [Git](https://git-scm.com/downloads) instalado, de uma conta no GitHub e de um editor de código, como o VS Code.

## Fluxo de trabalho

Se você não tem permissão de escrita neste repositório, faça um **fork** no GitHub primeiro e, no passo 1, troque `eubastosdev` pelo seu usuário.

1. Clone o repositório:

   ```bash
   git clone https://github.com/eubastosdev/projeto_teste.git
   cd projeto_teste
   ```

2. Crie uma branch para a sua mudança:

   ```bash
   git switch -c minha-mudanca
   ```

3. Edite os arquivos e registre a alteração:

   ```bash
   git add .
   git commit -m "Descreve o que mudou"
   ```

4. Envie a branch:

   ```bash
   git push -u origin minha-mudanca
   ```

5. Abra um pull request no GitHub e aguarde a revisão. Se o repositório for seu, faça o merge; se você usou um fork, quem mantém o projeto faz.

## Exercício: provoque um conflito

1. Crie duas branches a partir da `main`.
2. Altere a mesma linha deste README em cada uma, com textos diferentes.
3. Faça o merge da primeira na `main`.
4. Tente o merge da segunda, resolva o conflito e finalize o commit.

## Autor

**Luiz** · [GitHub](https://github.com/eubastosdev) · [LinkedIn](https://www.linkedin.com/in/luiz-pereira-3803a4335)
