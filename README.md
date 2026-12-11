# HYNCK

**Uma proposta de conexões humanas, implementada como protótipo front-end em Angular.**

Idealizei a Hynck durante minha formação em Front-End, como projeto de TCC. Minha proposta é aproximar quem precisa de ajuda de quem pode compartilhar conhecimento, experiência, atenção ou alguma habilidade.

> Neste portfólio apresento o produto, as telas e as decisões de desenvolvimento. O código-fonte é privado e os dados das demonstrações são fictícios.

![Dashboard da HYNCK, com ações para buscar e oferecer ajuda](media/screenshots/02-dashboard.png)

## A ideia

**Toda pessoa tem algo que pode ajudar outra.** Na HYNCK, uma mesma pessoa pode procurar ajuda em um momento e oferecer ajuda em outro, utilizando o mesmo perfil.

O produto tem dois caminhos principais:

1. Encontrar uma pessoa, consultar seu perfil e solicitar um atendimento.
2. Publicar uma necessidade para que outra pessoa possa oferecer ajuda.

Um **Hynck** é a conexão de atendimento. O **Hynckard** é o cartão de perfil que reúne o que alguém pode oferecer e as características humanas recebidas em avaliações.

## O que este projeto demonstra

- Componentes Angular standalone reutilizados em diferentes páginas.
- Navegação com Angular Router, carregamento por rota e guard de acesso demonstrativo.
- Formulários de cadastro e login com validações e onboarding em etapas.
- Busca de pessoas, filtros combinados e estados de disponibilidade.
- Pedidos comuns, urgentes e solidários.
- Fluxo de solicitação, aceite, chat, confirmação e avaliação bilateral.
- Layout responsivo, navegação inferior no mobile e filtros adaptados.
- Estado local com serviços, RxJS e persistência no navegador.

![Busca de pessoas com painel de filtros](media/screenshots/03-busca-filtros.png)

## Tecnologias

| Tecnologia | Aplicação no projeto |
| --- | --- |
| Angular 22 e TypeScript | Páginas, componentes, serviços e modelos tipados |
| Angular Router | Navegação, parâmetros e carregamento com `loadComponent` |
| Angular Forms | Reactive Forms no acesso; formulários vinculados a templates em outros fluxos |
| Angular Material e CDK | Elementos de interface e suporte ao ecossistema visual |
| RxJS | Estado compartilhado com `BehaviorSubject` e `Observable` |
| HTML e CSS | Estrutura, identidade visual e adaptação entre tamanhos de tela |
| Angular CLI, Vitest e Prettier | Ferramentas de desenvolvimento, testes e formatação |

Versões declaradas no projeto em dezembro de 2026.

## Implementado, simulado e futuro

| Situação | Exemplos |
| --- | --- |
| **Implementado no front-end** | Validações, navegação, busca/filtros locais, edição do próprio perfil, favoritos, criação de pedidos e atualização de estados |
| **Simulado** | Login e contas locais, respostas da outra pessoa no chat, aceite/confirmação da contraparte, pagamentos, carteira, notificações e dados iniciais |
| **Não disponível como integração real** | Autenticação no servidor, banco de dados, chat entre dispositivos, chamadas, vídeo e processamento financeiro |
| **Evolução possível** | API, autenticação segura, persistência centralizada, comunicação em tempo real, gateway de pagamento e ampliação dos testes |

As avaliações por características funcionam localmente. A comunicação em tempo real ainda faz parte da evolução planejada.

## Minha participação

Além da ideia inicial, defini o perfil único, o conceito de Hynckard e os principais fluxos. Escolhi as referências visuais, trabalhei na prototipação e fui refinando as telas conforme testava a aplicação no desktop e no mobile.

Usei ferramentas de IA como apoio à implementação e à investigação de erros. Ao longo do desenvolvimento, comparei alternativas, testei os fluxos e indiquei os ajustes necessários.

## Cadastro e primeiro acesso

O onboarding ajuda a pessoa a montar seu Hynckard: identidade, apresentação, habilidades, canais, valor e interesses. As capturas foram obtidas com uma conta fictícia.

| Boas-vindas | Habilidades | Hynckard criado |
| --- | --- | --- |
| ![Boas-vindas](media/screenshots/12-onboarding-boas-vindas.png) | ![Habilidades](media/screenshots/15-onboarding-habilidades.png) | ![Conclusão do onboarding](media/screenshots/20-onboarding-final-mobile.png) |

[Ver jornada completa](docs/galeria.md#cadastro-e-primeiro-acesso).

## Galeria

| Hynckard | Versão mobile |
| --- | --- |
| ![Cartão de perfil demonstrativo de Gabriel](media/screenshots/21-hynckard-gabriel-mobile.png) | ![Hynckard novo no onboarding](media/screenshots/19-hynckard-novo-mobile.png) |

O perfil novo começa sem características de avaliações anteriores; elas são apresentadas como resultado das conexões. O cartão de Gabriel mostra um perfil demonstrativo já preenchido.

![Configuração de assunto, duração e canais de um Hynck](media/screenshots/07-solicitacao.png)

![Interface real do chat com conversa simulada](media/screenshots/08-chat-simulado.png)

As imagens são capturas da aplicação. Algumas foram recortadas ou tiveram fotos ocultadas por privacidade. A foto de Gabriel foi autorizada para esta apresentação. O chat mostra uma simulação de outubro de 2026. As datas e os detalhes das capturas estão na [galeria completa](docs/galeria.md).

[Ver todas as telas](docs/galeria.md) · [Documentação técnica](docs/arquitetura.md) · [Fluxos e funcionalidades](docs/funcionalidades.md) · [Evolução e aprendizados](docs/evolucao.md)

## Demonstração visual

[Tour animado de capturas](media/tour-de-capturas.gif): sequência de telas reais para leitura rápida. O GIF reúne screenshots em sequência.

Este repositório reúne a documentação e as demonstrações; a aplicação executável permanece no repositório privado.

## Limites e próximos passos

Meus próximos passos incluem substituir os mocks por serviços reais, implementar autenticação e autorização no servidor, rever a persistência dos dados, integrar comunicação e pagamentos e ampliar os testes dos fluxos principais.

Mais detalhes em [limitações e evolução planejada](docs/limites-e-proximos-passos.md).

## Autor e direitos

**Andreik Costa** · Idealizador da HYNCK e desenvolvedor Front-End em formação.

O código-fonte e a marca são reservados. A publicação deste portfólio não concede licença sobre a implementação privada. Consulte [direitos e uso do material](DIREITOS.md).
