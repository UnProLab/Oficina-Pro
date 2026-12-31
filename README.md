# Oficina Pro — projeto Android

Projeto Android nativo em Kotlin, Jetpack Compose e Room, com armazenamento local e compilação através de GitHub Actions.

## Implementação incluída nesta versão

- Navegação escura por áreas e módulos da Oficina Pro; painel operacional sem montantes financeiros.
- Clientes com normalização e unicidade do telefone.
- Veículos com matrícula normalizada e única, histórico de propriedade e transferência sem duplicação.
- Receções que criam OR automaticamente; numeração anual sequencial persistida.
- Ordens de reparação, estados selecionáveis, motivo obrigatório de cancelamento e histórico de alterações.
- Intervenções sequenciais por OR, com estados próprios.
- Peças com custo, valorização e preço de venda; mão de obra por tempo ou preço direto; IVA histórico aplicado no registo.
- Orçamentos com revisões e validade.
- Pagamentos, aplicações e anulação com remoção das aplicações.
- Despesas e agenda básica.
- Histórico técnico, registo de manutenção preventiva por data/km e garantias associadas à intervenção original.
- Pesquisa de clientes, veículos e ordens.
- PIN com PBKDF2, alteração de PIN e bloqueio após cinco minutos de inatividade.
- Importação de fotografias originais e hash SHA-256.
- PDF de resumo interno e PDFs comerciais de orçamento/entrega por OR, com cliente, veículo, peças a preço de venda, mão de obra, IVA, validade do orçamento e total; os campos de custo e valorização de aquisição não são enviados ao gerador comercial.
- Registo de PDFs comerciais na base de dados com classificação COMERCIAL e hash SHA-256.
- Fotografias originais associáveis opcionalmente a uma OR/veículo, galeria visual e visualização ampliada com zoom e deslocamento.
- Backup manual `.opbackup` encriptado com AES-256-GCM/PBKDF2 e validação estrutural antes do restauro.
- Backup automático diário local, com encriptação AES-GCM por chave Android Keystore, duas gerações rotativas e histórico de execução. Só corre se a aplicação tiver sido utilizada recentemente e o dispositivo cumprir condições de bateria/armazenamento.
- Modelos de dados para descontos auditáveis, fornecedores, horários, ligações de documentos a várias OR e assinaturas.
- Regras financeiras puras para adiantamentos, reembolsos, alocações por OR, saldo em dívida, resultado estimado, conflitos de agenda e alertas de veículos não levantados.
- Agenda com vistas dia/semana/mês, horas de início/fim, estados por seleção e bloqueio de conflitos de horário.
- Assinatura opcional do cliente no ecrã de entrega, guardada em PNG original com SHA-256 e associada à OR; confirmação explícita e registo da ausência quando a entrega é feita sem assinatura.
- Regras de calendário para intervalos adjacentes, eventos cancelados/concluídos, pausas e horários de funcionamento.
- Agregação de relatórios que separa faturado, recebido, por receber, despesas pagas/por pagar, custos e resultado estimado de caixa.
- Migração Room 2→3 para as novas tabelas, sem apagar os dados anteriores.
- Workflow GitHub Actions para testes unitários e compilação da APK de depuração.

## Limitações ainda por concluir

Esta versão **ainda não satisfaz integralmente a especificação aprovada**. Permanecem por concluir, entre outras áreas:

- Descontos já têm regras puras para exclusão de elementos anteriormente descontados; falta integração transacional completa na interface para peça, intervenção, OR e documento, bem como refletir descontos em todos os PDFs e relatórios.
- Aplicação de adiantamentos e reembolsos com repartição explícita por várias OR, incluindo a interface de seleção de cada parcela.
- PDF comercial de receção, documento conjunto de várias OR e assinatura desenhada no ecrã de receção; a assinatura no ecrã de entrega já está disponível. O PDF de orçamento/entrega por OR ainda não integra todos os descontos/revisões/aprovações por intervenção.
- Associação guiada de fotografias a todas as fases, categorias e avisos de armazenamento. A galeria visual e zoom/pan já estão disponíveis.
- Agenda ainda sem configuração de horários/feriados diretamente na interface, avisos automáticos de atrasos, edição/reagendamento com histórico completo e planeamento de vários dias.
- Gestão configurável completa de fornecedores, categorias, serviços, métodos de pagamento e listas de estados.
- Encriptação integral da base de dados em repouso, limitação progressiva de tentativas de PIN e ocultação da pré-visualização nas aplicações recentes.
- Ecrã de pré-validação do restauro com contagens, espaço necessário, ID da oficina e compatibilidade detalhada; validação de restauro entre versões.
- Migrações de base de dados posteriores, testes instrumentados em dispositivos e validação real em telemóvel/tablet.
- Reprodução fiel da fotografia de referência visual enviada na conversa. Essa imagem não está incluída nos ficheiros acessíveis a esta execução.

Não utilizar esta versão como sistema de gestão de oficina em produção até estas áreas estarem concluídas e testadas.

## Compilação

O workflow instala JDK 17, Gradle 8.9 e Android SDK Platform 35, executa `:app:testDebugUnitTest` e `:app:assembleDebug`, e publica `app/build/outputs/apk/debug/app-debug.apk` como artefacto `OficinaPro-debug-apk`.

A compilação Android não foi executada neste ambiente porque não está disponível Android SDK/Gradle local. Foram executados testes isolados das regras puras de negócio com Kotlin; 14 verificações anteriores e 6 verificações adicionais das regras de agenda e relatórios passaram isoladamente com Kotlin. A compilação integral Android ainda não foi executada neste ambiente. O workflow GitHub Actions continua a ser necessário para validar a compilação Android e os testes JUnit integrados.
