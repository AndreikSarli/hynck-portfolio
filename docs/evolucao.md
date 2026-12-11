# Evolução, desafios e aprendizados

## Construção do projeto

Comecei pela proposta do produto e pelas referências visuais. Em julho de 2026, trabalhei em ajustes de interface, autenticação, responsividade e fluxos em Angular. Depois preparei materiais para apresentar o projeto, inclusive uma apresentação em inglês.

## Decisões que deram forma à HYNCK

| Desafio | Evolução trabalhada | Aprendizado |
| --- | --- | --- |
| Separar quem pede de quem ajuda sem duplicar contas | Perfil único e papéis por atendimento | Modelar o produto antes de criar áreas independentes |
| Mostrar identidade humana além de habilidades | Hynckard com Quem é e Pode ajudar com | Origem e significado dos dados importam tanto quanto o layout |
| Simular uma conversa convincente | Resposta apenas da contraparte e indicação de digitação | Um protótipo precisa manter claras as ações do usuário e da automação |
| Explicar canais ainda indisponíveis | Aviso honesto para áudio, chamada e vídeo | Estados indisponíveis devem informar sem fingir uma operação real |
| Retomar a conta correta | Rodadas de revisão de sessão, identidade e lembrança de login | Estado de perfil, conta e sessão não são a mesma coisa |
| Ajustar a experiência mobile | Botões, footer, barra inferior, filtros e dimensionamento de cards | Compilar não garante que um fluxo esteja visualmente correto |
| Compor a landing com desktop e telefone | Substituição de arquivos, recortes e ajustes de escala | Caminho dos assets, enquadramento e proporção precisam ser verificados no navegador |
| Tratar um atendimento não concluído | Relato e status Em tratativa | É preciso distinguir confirmação visual de um processo real de suporte |
| Manter o projeto estável | Uma tentativa de renomeação ampla foi abandonada | Mudanças amplas perto da entrega podem trazer pouco benefício e maior risco |

Esses foram alguns dos desafios que encontrei durante o desenvolvimento. A cobertura de testes automatizados ainda precisa evoluir.

## O que este trabalho me ajudou a praticar

Como desenvolvedor em formação, o projeto me deu contato com componentes standalone, navegação, serviços, tipagem, formulários, estado observável e responsividade. Também exercitei transformar uma ideia em critérios de aceitação, comparar telas e identificar situações em que o fluxo não correspondia ao esperado.

Com o apoio de IA, pude investigar problemas de código e testar soluções. Quero aprofundar meus fundamentos para conseguir explicar as decisões e resolver cada vez mais problemas com autonomia.

## O que ainda exige aprofundamento

- Testes automatizados de cadastro, sessão, regras de disponibilidade e conclusão de atendimento.
- Separação de responsabilidades do serviço central de mocks.
- Integração HTTP, tratamento de falhas e autenticação com backend.
- Revisão consistente do ciclo de vida das assinaturas RxJS.
- Acessibilidade verificada com teclado, leitores de tela e aparelhos reais.
- Contratos de persistência, autorização e proteção dos dados.
