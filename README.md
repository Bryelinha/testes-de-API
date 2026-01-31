# testes-de-API
cypress/
├── e2e/
│   └── api/
│       └── usuarios/
│           └── usuarios.spec.cy.js
│
├── fixtures/
│   └── usuarios.json
│
├── support/
│   ├── commands.js
│   └── e2e.js
│
└── cypress.config.js

module.exports = {
  e2e: {
    baseUrl: 'https://api.exemplo.com'
  }
}
Cypress.Commands.add('listarUsuarios', () => {
  return cy.request({
    method: 'GET',
    url: '/usuarios'
  })
})

Cypress.Commands.add('criarUsuario', (dados) => {
  return cy.request({
    method: 'POST',
    url: '/usuarios',
    body: dados
  })
})

Cypress.Commands.add('atualizarUsuario', (id, dados) => {
  return cy.request({
    method: 'PUT',
    url: `/usuarios/${id}`,
    body: dados
  })
})

Cypress.Commands.add('deletarUsuario', (id) => {
  return cy.request({
    method: 'DELETE',
    url: `/usuarios/${id}`
  })
})describe('Testes da API - Usuários', () => {

  it('GET - Deve listar os usuários', () => {
    cy.listarUsuarios().then((resposta) => {
      expect(resposta.status).to.eq(200)
      expect(resposta.body).to.be.an('array')
      expect(resposta.headers).to.have.property('content-type')
    })
  })

  it('POST - Deve criar um novo usuário', () => {
    cy.fixture('usuarios').then((usuario) => {
      cy.criarUsuario(usuario).then((resposta) => {
        expect(resposta.status).to.eq(201)
        expect(resposta.body).to.have.property('id')
        expect(resposta.body.nome).to.eq(usuario.nome)
        expect(resposta.body.email).to.eq(usuario.email)
      })
    })
  })

  it('PUT - Deve atualizar um usuário existente', () => {
    cy.fixture('usuarios').then((usuario) => {
      cy.criarUsuario(usuario).then((respostaCriacao) => {
        const idUsuario = respostaCriacao.body.id

        cy.atualizarUsuario(idUsuario, { nome: 'Nome Atualizado' })
          .then((respostaAtualizacao) => {
            expect(respostaAtualizacao.status).to.eq(200)
            expect(respostaAtualizacao.body.nome).to.eq('Nome Atualizado')
          })
      })
    })
  })

  it('DELETE - Deve remover um usuário', () => {
    cy.fixture('usuarios').then((usuario) => {
      cy.criarUsuario(usuario).then((respostaCriacao) => {
        const idUsuario = respostaCriacao.body.id

        cy.deletarUsuario(idUsuario).then((respostaExclusao) => {
          expect(respostaExclusao.status).to.eq(204)
        })
      })
    })
  })

})

