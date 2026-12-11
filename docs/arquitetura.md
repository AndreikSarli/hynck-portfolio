# Arquitetura e tecnologias

## Visão geral

A aplicação é uma SPA Angular, inicializada com `bootstrapApplication`. Utiliza componentes standalone, injeção de dependências, serviços compartilhados e Angular Router. Não há backend integrado nesta versão.

```text
Navegação e páginas Angular
          |
          v
Componentes reutilizáveis e formulários
          |
          v
Serviços de autenticação mock e dados demonstrativos
          |
          v
Estado em memória com RxJS + armazenamento no navegador
```

O desenho resume a organização da aplicação.

## Organização por responsabilidade

| Área | Responsabilidade |
| --- | --- |
| Páginas | Landing, acesso, onboarding, dashboard, busca, pedidos, perfil, mensagens, histórico, carteira, configurações e conteúdo institucional |
| Componentes | Hynckard, pedido, carrossel, busca, filtros, botões, inputs, estado vazio, status e fluxo de atendimento |
| Layout | Navbar, menu da conta, navegação mobile e footer |
| Serviços | Dados locais, sessão demonstrativa, perfis, favoritos, pedidos, atendimentos, notificações e avaliações |
| Interfaces | Contratos TypeScript para usuários, pedidos, mensagens, avaliações, conexões e estados de atendimento |
| Guard | Redirecionamento de quem não possui sessão demonstrativa e continuidade do onboarding |

## Stack verificada

O projeto declara Angular 22, Angular Material/CDK 22, RxJS 7.8, TypeScript 6.0, Angular CLI/build 22, Vitest 4 e Prettier 3. As versões exatas instaladas podem variar dentro das faixas declaradas.

O estilo utilizado é **CSS**, não SCSS. Há estilos globais e estilos por componente. A configuração de build copia recursos a partir de `public`; a existência de arquivos em outra pasta de imagens não significa que serão publicados automaticamente.

## Rotas e navegação

As páginas são carregadas com `loadComponent`. O roteamento utiliza parâmetros de perfil e atendimento, além de query parameters em alguns caminhos de entrada e destaque de pedidos. Existe restauração de rolagem e suporte a âncoras.

| Grupo | Rotas de interface |
| --- | --- |
| Público | `/`, `/login`, `/cadastro`, `/sobre`, `/termos`, `/privacidade` |
| Acesso demonstrativo | `/onboarding`, `/dashboard`, `/encontrar`, `/pedidos`, `/perfil/:id`, `/mensagens`, `/mensagens/:id`, `/historico`, `/carteira`, `/configuracoes` |

O guard consulta a sessão local e pode direcionar ao onboarding pendente. O login possui uma lista de destinos internos permitidos para redirecionamento. Essas medidas organizam o fluxo da SPA, mas **não substituem autenticação e autorização no servidor**.

## Formulários

Cadastro e login utilizam Reactive Forms. O cadastro inclui validações de nome, e-mail, senha, confirmação, intenção inicial e aceite de termos e privacidade. Há validações de grupo e mensagens de erro.

Outros fluxos usam FormsModule e vinculação com o template, incluindo etapas do onboarding, edição de perfil e configuração de atendimento. Assim, o projeto combina as duas abordagens de formulários.

## Estado e persistência

O serviço central de dados mantém coleções e estados com `BehaviorSubject`, expõe observáveis e realiza transformações com operadores RxJS. As páginas assinam esses dados e atualizam sua interface.

Há persistência de parte da experiência no navegador, como contas de demonstração, perfis criados, pedidos, favoritos, avaliações e atendimentos. A escolha de lembrar o login diferencia a persistência da sessão. Sair encerra a sessão; resetar a demonstração é uma ação diferente e pode apagar as contas criadas localmente.

Isso implica limites importantes:

- Dados pertencem àquele navegador e origem, não a uma conta sincronizada em servidor.
- Apagar dados do navegador, usar outro aparelho ou executar reset pode remover a experiência local.
- Os dados locais não formam uma fronteira de segurança.
- O formato persistido e a restauração de datas e identidades precisam ser tratados com cuidado.

Nesta versão não utilizo NgRx, WebSocket ou API HTTP de negócio.

## Componentes e contratos

O Hynckard recebe dados e opções por inputs e é reutilizado no dashboard, na busca e na prévia do onboarding. O cartão de pedido concentra a apresentação da necessidade. O fluxo de Hynck organiza etapas em um modal/componente próprio, enquanto mensagens possui uma página dedicada.

Modelos tipados reduzem ambiguidades de status e entidades. A validação e a autorização no servidor fazem parte de uma etapa futura.

## Responsividade

São usados media queries, Grid, Flexbox, limites de dimensões e adaptação dos controles. A busca apresenta filtros laterais em telas largas e painel próprio no mobile. A navegação principal ganha uma barra inferior, com atenção à área segura do dispositivo.

Durante os refinamentos, revisei a largura dos cards, os chips, o alinhamento dos botões, o footer e as miniaturas da landing. As capturas foram feitas em viewport desktop de 1280 × 720 e mobile de 390 × 844 (845 pixels de altura reportados pelo navegador). Ainda faltam testes em aparelhos físicos.

## Escala e manutenção

A centralização dos mocks permitiu demonstrar o produto sem servidor, mas concentrou muitas responsabilidades. Pretendo separar acesso a dados, sessão, busca e atendimento, introduzir contratos de API e ampliar os testes.
