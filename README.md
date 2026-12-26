# AuditSys

AuditSys é um software utilitário portátil desenvolvido pela **MProgram Corp.** com o intuito de auditar a segurança, a integridade e as conexões de rede do Windows em tempo real, reunindo monitoramento de tráfego de saída, auditoria do Windows Defender Firewall, verificação avançada de persistência e autoruns, análise de memória ativa, comparação com ponto seguro do sistema, validação de assinatura digital e hash SHA-256 de módulos ativos, além de ferramentas oficiais de reparo do sistema (SFC / DISM) e exportação de relatórios em uma interface gráfica moderna e responsiva.

---

## Pré-requisitos

- **Sistema Operacional**: Windows 10 ou Windows 11 (64-bit). *(Obs: Em outras versões do Windows, o AuditSys não foi testado!)*
- **Permissões**: Requer execução como Administrador (solicitada automaticamente via UAC) para inspecionar todos os processos do sistema, consultar e remover regras do Firewall, desabilitar itens de persistência e executar reparos via SFC e DISM.

O AuditSys é um executável nativo 100% portátil, sem dependências externas, sem instalador e com renderização sob demanda.

---

## Funcionalidades

### Dashboard & Saúde do Sistema
- **Pontuação de Saúde em Tempo Real**: Indicador visual circular (0–100) que avalia o estado geral do computador separando **Ameaças Críticas** de **Avisos Informativos**, com detalhamento das penalidades por módulo (Rede, Firewall, Integridade, Persistência e Memória).
- **Varredura Completa Assíncrona**: Executa simultaneamente os módulos de auditoria em segundo plano sem travar a interface.
- **Exportação de Relatórios**: Exporte o diagnóstico completo em **JSON** ou **Markdown** com um clique e abra diretamente o relatório gerado no Explorador de Arquivos.

### Tráfego de Saída (Monitor de Rede)
- **Inspeção de Conexões TCP/UDP (IPv4 & IPv6)**: Lista conexões ativas com processo, PID, verificação de assinatura digital, resolução reversa de DNS e inteligência de IP (organização, país e classificação de provedor confiável ou rede local).
- **Filtros Rápidos & Lista de Confiança**: Filtre por **Todos**, **Suspeitos**, **Sem Assinatura** ou **Apenas Externos**, pesquise instantaneamente e gerencie aplicativos confiáveis (**Whitelist**).
- **Ações de Resposta Imediata**: Inspecione detalhes completos (linha de comando, executável, endpoint), abra a pasta do binário, aplique **Kill & Block** (encerra o processo e cria regra de bloqueio de saída no Firewall) ou envie executáveis suspeitos para **Quarentena** segura.

### Auditoria de Firewall
- **Mapeamento do Windows Defender Firewall**: Lista regras cadastradas exibindo direção (Entrada/Saída), ação (Permitir/Bloquear), protocolo, portas e validação da assinatura digital do executável associado.
- **Detecção de Riscos, Regras Órfãs & Confiança**: Destaca regras de **Alto Risco** e **Regras Órfãs** cujos executáveis não existem mais no disco, com filtro automático de ruído do sistema e opção para marcar regras/aplicativos como **Confiáveis**.
- **Limpeza Rápida**: Remova regras individuais suspeitas ou limpe todas as regras órfãs com um clique.

### Integridade & Persistência
- **Caça Avançada a Persistência & Autoruns**: Audita pontos de inicialização do Windows — incluindo Registro, pastas **Startup**, **Tarefas Agendadas**, **Serviços** de terceiros, assinaturas de eventos, interceptadores de execução, sobrescritas de componentes e **Drivers** — permitindo desabilitar com segurança os vetores suportados e sinalizando itens que exigem revisão manual.
- **Integridade de Módulos e DLLs**: Verifica executáveis e DLLs carregados nos processos ativos, validando assinaturas digitais e exibindo o hash **SHA-256** com cópia rápida e atalho direto para consulta no **VirusTotal**.
- **Reparo Oficial do Windows (SFC / DISM)**: Execute `sfc /scannow` ou `DISM /Online /Cleanup-Image /RestoreHealth` diretamente pela interface com barra de progresso em tempo real e cancelamento seguro.

### Proteção & Mudanças
- **Histórico de Mudanças (Ponto Seguro)**: Salve um retrato limpo do sistema (**Salvar Ponto Seguro**) e compare posteriormente (**Ver o que Mudou**) para identificar rapidamente novos itens, alterações ou remoções em persistência, drivers, regras de Firewall e portas abertas.
- **Memória Ativa**: Identifica processos com comportamento anômalo em memória e executáveis disfarçados fora de diretórios legítimos do sistema, com filtros por severidade e opção para ocultar processos legítimos conhecidos.

---

## Como usar

1. Faça o download do [AuditSys v1.1.0](https://github.com/MProgramCorp/AuditSys/releases/tag/v1.1.0) (versão mais recente).
2. Execute diretamente o arquivo `AuditSys.exe` e confirme a elevação do UAC — não requer instalação.
3. Aguarde a varredura inicial automática e navegue pelas abas superiores (**Dashboard**, **Tráfego de Saída**, **Auditoria de Firewall**, **Integridade & Persistência** e **Proteção & Mudanças**) para inspecionar alertas, salvar um ponto seguro ou exportar relatórios.

---

## Sugestões e Relato de Problemas

Feedbacks para o projeto são sempre bem-vindos! Se você tiver alguma sugestão, melhoria ou encontrar algum problema:
1. Abra uma **Issue** relatando o caso ou propondo uma nova funcionalidade.

---

## Contato

- **Suporte**: [suporte@mprogram.com.br](mailto:suporte@mprogram.com.br)
- **Sugestões e Contato Geral**: [contato@mprogram.com.br](mailto:contato@mprogram.com.br)
- **Organização GitHub**: [MProgramCorp](https://github.com/MProgramCorp)

---

## Licença

Todos os direitos reservados à **MProgram Corp.**

## Notas de Lançamento

Acompanhe o histórico completo de versões na aba [Releases](https://github.com/MProgramCorp/AuditSys/releases) do AuditSys.

---

Agradecemos pelo seu apoio contínuo ao **AuditSys**. Estamos comprometidos em oferecer a melhor experiência possível. Entre em contato conosco para sugestões ou feedback.
