# Olá, eu sou Ryan Guilherme

Desenvolvedor de software · Sistemas de gestão e aplicações web

**Português (BR)** | [English](https://github.com/ryangrc/ryangrc/blob/main/README.en.md)

Estudo **Análise e Desenvolvimento de Sistemas** e **Administração**. Construo soluções digitais com foco na rotina de pequenos negócios, conectando organização de processos, dados e desenvolvimento web.

Meus projetos exploram gestão de estoque, pedidos, compras e indicadores, além de interfaces responsivas e integração com APIs. Uso inteligência artificial como apoio ao desenvolvimento e continuo aprofundando meus conhecimentos em arquitetura, autenticação e bancos de dados.

## Projetos em destaque

### Repor — Estoque, reposição e compras

Sistema de gestão · Aplicação publicada com acesso autenticado

Centraliza produtos, movimentações e compras para ajudar pequenos negócios a acompanhar o estoque e identificar necessidades de reposição.

[![Tela pública de entrada do Repor em desktop, com identidade azul e formulário de acesso](assets/repor-desktop.jpg)](https://repor-estoque.vercel.app)

**Tecnologias:** Next.js, React, TypeScript, Tailwind CSS, Turso/SQLite e Vercel.

[Abrir aplicação](https://repor-estoque.vercel.app) · [Código-fonte](https://github.com/ryangrc/repor-estoque)

<details>
<summary>Ver funcionalidades, arquitetura e versão mobile</summary>

- Cadastro de produtos e categorias, níveis mínimo e ideal e histórico de movimentações.
- Listas de compras e confirmação de recebimento com atualização do estoque.
- Administradores e colaboradores com permissões de acesso.
- Convites de ativação e recuperação de senha por e-mail, dependentes da configuração do serviço de envio.
- Sessões HttpOnly, proteção CSRF, hash de senhas e registros de auditoria.
- Banco remoto Turso, consultas parametrizadas e operações em lote transacionais.

**Escopo:** sistema de estoque e compras. A descrição não pressupõe uma plataforma SaaS multiempresa; o isolamento entre negócios em uma mesma instalação não foi confirmado.

<img src="assets/repor-mobile.jpg" alt="Tela de entrada do Repor em celular, com campos de e-mail e senha" width="300">

*Capturas reais da tela pública de entrada. O painel operacional exige autenticação.*

</details>

### PJ Burguer — Gestão de uma hamburgueria

ERP / PDV · Projeto de TCC aplicado a um negócio real · Evolução full stack

Reúne pedidos, fichas técnicas, estoque e informações financeiras para apoiar a operação de uma hamburgueria de pequeno porte e compreender a relação entre vendas, consumo de insumos e custos.

[![Tela pública de entrada do PJ Burguer em desktop, com identidade da hamburgueria e formulário de acesso](assets/pj-burguer-desktop.jpg)](https://p-jotabuguer.vercel.app)

**Código público:** HTML, CSS e JavaScript; backend com Node.js, Express, PostgreSQL, JWT e Socket.IO.

[Abrir aplicação](https://p-jotabuguer.vercel.app) · [Código-fonte](https://github.com/ryangrc/p-jotabuguer)

<details>
<summary>Ver funcionalidades e estágio da integração</summary>

Implementado no frontend do repositório:

- Pedidos, vendas, cardápio e acompanhamento das etapas de atendimento.
- Produtos, ingredientes e fichas técnicas com baixa automática de insumos.
- Compras, movimentações e alertas de estoque.
- Indicadores financeiros, custo da mercadoria vendida, despesas e estimativas de lucro.
- Perfis de administrador e operador, backup JSON e exportação CSV.

**Arquitetura em evolução:** o frontend público ainda utiliza `localStorage`. O repositório inclui uma API Express com PostgreSQL, autenticação JWT e estrutura para eventos com Socket.IO; o plano de migração descreve a integração gradual com o frontend.

**Publicação:** a aplicação na Vercel apresenta uma tela de acesso diferente da versão do repositório. A sincronização entre dispositivos e a infraestrutura de banco dessa publicação não foram verificadas em sessão autenticada. Neon não é apresentado como tecnologia confirmada.

<img src="assets/pj-burguer-mobile.jpg" alt="Tela de acesso da equipe do PJ Burguer em celular" width="300">

*Capturas reais da tela pública de entrada; não exibem pedidos, clientes ou valores financeiros.*

</details>

## Também construindo com propósito

### Cidade Consciente — Informação e participação urbana

Projeto acadêmico em equipe · ODS 11

Aplicação com guias sobre temas urbanos, busca por assunto e formulário de participação. Explora interfaces com React, integração com a API de localidades do IBGE e persistência no navegador.

**Tecnologias:** React, Vite, JavaScript, Bootstrap, HTML e CSS.

**Estado atual:** implementação disponível no repositório. As sugestões ficam no navegador e não são enviadas à prefeitura ou compartilhadas com outros usuários.

[Código e detalhes](https://github.com/ryangrc/cidade_consiente_lgr) · [Capturas reais do projeto](https://github.com/ryangrc/cidade_consiente_lgr/tree/main/evidencias) · [Primeira versão em HTML/CSS](https://github.com/ryangrc/cidade-consiente)

## Administração e tecnologia

Minha trajetória de estudos nas duas áreas orienta a forma como desenvolvo: entender a rotina, organizar os dados e transformar necessidades operacionais em funcionalidades úteis.

- **Aplicações web:** interfaces, formulários, estado e integração com APIs.
- **Gestão empresarial:** estoque, compras, pedidos e indicadores.
- **Aprendizado contínuo:** modelagem de dados, autenticação, testes e publicação em nuvem.

[Explore meus repositórios](https://github.com/ryangrc?tab=repositories)
