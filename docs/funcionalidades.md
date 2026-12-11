# Funcionalidades e fluxos

## Situação atual

**Funcional local** significa que existe comportamento executado no navegador. **Simulado** significa que uma contraparte, dado ou operação externa é representado por lógica e exemplos locais. **Planejado** indica integrações futuras.

| Área | Comportamento atual | Limite |
| --- | --- | --- |
| Landing | Apresentação do produto, navegação e entrada para cadastro/login | Indicadores e depoimentos fictícios |
| Cadastro | Validações, intenção inicial e aceite obrigatório | Conta demonstrativa local |
| Login | Validação, lembrança e retomada da sessão | Autenticação local, sem servidor |
| Onboarding | Etapas de identidade, bio, habilidades, interesses, canais e valor; prévia do cartão | Dados locais; não há verificação documental |
| Dashboard | Pessoas disponíveis, pedidos, sugestões e atalhos | Sugestões por regras e dados de exemplo |
| Hynckard | Perfil resumido, chips, status, favoritos, valor e ações | Características e estatísticas iniciais demonstrativas |
| Busca | Texto, assuntos, características, status, canais e faixa de valor | Busca e ordenação locais, com dados auxiliares de demonstração |
| Pedidos | Criação, filtros por tipo, próprios pedidos e aceite quando disponível | Não distribui pedidos entre dispositivos |
| Perfil | Visualização, edição do próprio perfil e favoritos | Contagens, gráficos e parte do histórico são exemplos |
| Hynckar | Assunto, duração, chat padrão e opções do perfil, valor e etapa de pagamento | Não inicia comunicação bancária ou audiovisual |
| Mensagens | Envio local, histórico de conversa, contador e indicação de digitação | Respostas da outra pessoa automatizadas |
| Conclusão | Confirmação das partes e avaliação com três características | A contraparte pode ser simulada |
| Contestação | Relato, confirmação visual e status Em tratativa | Sem serviço real de suporte, prazo ou acompanhamento externo |
| Carteira | Tela de saldos e movimentos demonstrativos | Página com exemplos fixos; Sacar/Depositar sem operação financeira real |
| Histórico | Listagem de conexões e estados | Histórico local |
| Notificações | Exibição e estados locais, incluindo eventos do fluxo | Sem push ou sincronização externa |
| Termos e privacidade | Conteúdo institucional e contexto de header | Conteúdo demonstrativo |

## Buscar alguém

1. Entrar na experiência demonstrativa e concluir o onboarding quando necessário.
2. Buscar por um assunto ou consultar pessoas disponíveis.
3. Combinar filtros e visualizar o Hynckard/perfil.
4. Abrir Hynckar e configurar assunto, duração e canais.
5. Avançar pelo pagamento fictício e aceite demonstrativo.
6. Iniciar a conversa, finalizar, confirmar e avaliar.

O chat é mantido como canal padrão. As demais formas de atendimento dependem das opções do perfil. Áudio, chamada e vídeo possuem representação na interface, mas não transmissão real nesta versão.

## Publicar uma necessidade

1. Abrir Quem precisa e Criar pedido.
2. Informar a necessidade, assuntos e características desejadas.
3. Definir as opções do pedido, incluindo tipo comum, urgente ou solidário.
4. Publicar no conjunto local de pedidos.
5. Demonstrar aceite e encaminhamento ao atendimento.

Urgência e solidariedade são propriedades do pedido. Um pedido solidário representa ajuda sem cobrança.

## Disponibilidade

Os estados Disponível, Em Hynck e Offline influenciam a apresentação e as ações. A interface impede aceitar pedidos ou iniciar novas conexões quando o usuário não está disponível. A disponibilidade é mantida localmente, sem presença compartilhada em rede.

## Estados do atendimento

O fluxo demonstrativo cobre pendência, aceite, atendimento, espera de confirmação, processamento/liberação simulados e conclusão. Também há recusa, cancelamento e contestação. Os estados financeiros são simulados.

## Avaliação e tratativa

Na interface de avaliação, o envio exige três características. O serviço aplica os votos ao perfil local e atualiza observadores. O fluxo representa avaliação bilateral e pode preencher a outra parte de forma simulada.

O fluxo de contestação demonstra a interface de relato e acompanhamento. Ainda falta implementar o registro completo e o tratamento por uma equipe de suporte.
