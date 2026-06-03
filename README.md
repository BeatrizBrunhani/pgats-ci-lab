[![Code coverage badge](https://img.shields.io/badge/coverage-100%25-brightgreen)](https://stryker-mutator.io/robo-coasters-example/reports/coverage/lcov-report/index.html)
[![Mutation testing badge](https://img.shields.io/endpoint?style=flat&url=https%3A%2F%2Fbadge-api.stryker-mutator.io%2Fgithub.com%2Fstryker-mutator%2Frobo-coasters-example%2Fmaster)](https://dashboard.stryker-mutator.io/reports/github.com/stryker-mutator/robo-coasters-example/master)

# PGATS - CI - Lab

## Pré-requisitos

1. Instale o [git](https://git-scm.com)
2. Instale o [nodejs](https://nodejs.org/)
3. Instale o Yarn - `npm install -g yarn`
4. Faça um _Fork_ do projeto
5. Clone o repositório para sua máquina (seu fork)
6. Instale as dependências
   ```shell
   cd pgats-ci-lab
   yarn
   ```
7. Execute os testes de unidade - isso vai gerar um relatório
   ```shell
   yarn run test
   ```
8. Abra o relatório de cobertura de código em `reports/coverage/lcov-report`
9. Execute os testes de mutação com o Stryker
   ```shell
   yarn run test:mutation
   ```
10. Abra o relatório de mutação em `reports/mutation`
11. Instale os navegadores do Playwright
    ```shell
    npm exec playwright install
    ```
12. Execute os testes end-to-end com o Playwright
    ```shell
    npm run e2e
    ```
13. Execute a aplicação com `npm start`
14. Acesse a aplicação publicada [neste link](https://pgats-ci-example.netlify.app)

## GitLab CI

Este repositório inclui um pipeline GitLab CI em `.gitlab-ci.yml` com os seguintes estágios:

- `lint` — validação via `npm run lint`
- `test` — execução de testes unitários com `npm test`
- `e2e` — execução de testes end-to-end com `npm run e2e`
- `mutation` — execução manual de testes de mutação com `npm run test:mutation`

Para ativar, basta adicionar o repositório ao GitLab e o pipeline será executado automaticamente a cada push no branch padrão.

---

💜⚡️
# pgats-ci-lab
