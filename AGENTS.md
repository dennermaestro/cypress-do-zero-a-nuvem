# Cypress, do Zero à Nuvem

Fork do curso da Escola Talking About Testing (`wlsf82/cypress-do-zero-a-nuvem`), com os exercícios resolvidos pelo Denner. Os testes cobrem a aplicação CAC TAT, um formulário estático em `src/`.

## Comandos

```bash
npm install
npm test                                              # headless
npm run cy:open                                       # interface do Cypress
npx cypress run --spec cypress/e2e/CAC-TAT.cy.js      # um arquivo
```

- `npm run test:cloud` grava no Cypress Cloud e precisa de `CYPRESS_RECORD_KEY`. É o comando do CI; localmente, use `npm test`.
- Os scripts `:mobile` passam `viewportWidth` duas vezes. Para simular celular, use `npx cypress run --config viewportWidth=410,viewportHeight=860`.

## Onde fica cada coisa

- `cypress/e2e/`: `CAC-TAT.cy.js` (formulário) e `Privacy-policy.cy.js` (política de privacidade)
- `cypress/support/commands.js`: comandos customizados, como `fillMandatoryFieldsAndSubmit`
- `cypress/fixtures/`: arquivos usados nos testes de upload
- `src/`: a aplicação testada
- `lessons/`: material do curso

## Regras

- `src/` e `lessons/` vêm do curso: não altere para fazer um teste passar.
- É um repositório de estudo. Mantenha as soluções alternativas do mesmo exercício; elas são intencionais.
- As páginas são abertas por caminho local (`cy.visit('./src/index.html')`), sem servidor.
- As mensagens de sucesso e erro somem após 3 segundos. Controle o tempo com `cy.clock()` e `cy.tick(3000)`, não com `cy.wait()`.
- Títulos dos testes em português.
- PRs vão para este fork, não para o repositório original.
