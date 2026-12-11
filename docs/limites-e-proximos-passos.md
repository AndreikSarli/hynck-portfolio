# Limitações e próximos passos

## Limitações atuais

1. **Sem backend de negócio.** Não há persistência centralizada ou autorização entre usuários em servidor.
2. **Autenticação demonstrativa.** O fluxo local é útil para apresentação, mas não deve receber senhas reais nem ser tratado como mecanismo seguro de produção.
3. **Chat local.** A aplicação envia mensagens dentro do estado local e simula respostas. Não há conversa entre navegadores, entrega garantida ou sincronização em tempo real.
4. **Canais audiovisuais indisponíveis.** Controles existem, mas áudio, chamada e vídeo não transmitem mídia.
5. **Financeiro fictício.** Valores, taxa, reserva, processamento e liberação são parte da simulação. A tela de carteira utiliza exemplos; seus botões não efetuam depósitos ou saques.
6. **Dados de exemplo.** Perfis, comentários, gráficos, contagens, depoimentos e sugestões iniciais não comprovam usuários reais, satisfação, moderação ou resultado financeiro.
7. **Tratativa incompleta.** Existe UX de contestação, mas não operação real de suporte ou armazenamento dedicado completo do relato.
8. **Dados vinculados ao navegador.** Reset, limpeza de armazenamento ou troca de dispositivo podem remover ou isolar os dados criados.
9. **Testes limitados.** O projeto tem Vitest configurado e teste inicial. Ainda falta ampliar os testes dos fluxos; o build e a suíte não foram executados novamente para esta galeria.
10. **Acessibilidade e compatibilidade não certificadas.** Há uso de rótulos e adaptações, mas não auditoria completa de WCAG, leitores de tela ou matriz de aparelhos.

Os números da comunidade e as mensagens promocionais da interface fazem parte da demonstração do conceito.

## Integrações possíveis

| Frente | Trabalho necessário antes de operação real |
| --- | --- |
| API e banco de dados | Contratos, validação, autorização por recurso, persistência e tratamento de falhas |
| Identidade | Provedor/servidor de autenticação, recuperação de conta e sessão apropriada |
| Chat | Transporte em tempo real, histórico no servidor, entrega, reconexão e privacidade |
| Pagamento | Gateway, confirmação por servidor, idempotência, conciliação e regras de reembolso |
| Vídeo e chamada | Provedor de comunicação, permissões, disponibilidade e controle de sessão |
| Suporte | Modelo de reclamação, acompanhamento e regras operacionais |
| Qualidade | Testes unitários/integrados, testes de ponta a ponta e revisão de acessibilidade |

Ainda não defini a stack de backend, os fornecedores ou o prazo dessas integrações.

## Critério de evolução

Quero começar fortalecendo os fluxos e testes locais. Depois, definir contratos e autenticação, integrar persistência e avançar para comunicação e pagamentos.
