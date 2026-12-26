# Releases

## [Versão 1.1.0](https://github.com/MProgramCorp/AuditSys/releases/tag/v1.1.0)
*Versão mais recente do ProcessLock*

### Novas Funcionalidades:

- **Histórico de Mudanças (Ponto Seguro)**: Agora é possível salvar um retrato confiável do sistema (**Salvar Ponto Seguro**) e comparar a qualquer momento (**Ver o que Mudou**) para identificar novos itens, alterações ou remoções em persistência, drivers, regras de Firewall e portas abertas.
- **Memória Ativa**: Nova análise em tempo real para identificar processos com comportamento anômalo em memória e executáveis disfarçados fora de diretórios legítimos do Windows, com filtros por severidade e opção para ocultar processos legítimos conhecidos.
- **Vetores Avançados de Persistência**: A auditoria de inicialização agora abrange também assinaturas de eventos, interceptadores de execução, sobrescritas de componentes, extensões de inicialização e drivers do sistema, sinalizando claramente itens que exigem revisão manual.
- **Firewall Mais Limpo & Lista de Confiança**: Filtragem aprimorada de regras padrão do sistema e aplicativos da loja (reduzindo falsos positivos), além de botão direto para marcar regras/aplicativos como **Confiáveis** e feedback visual das ações executadas.
- **Pontuação de Saúde & Relatórios Atualizados**: O cálculo de saúde do Dashboard e os relatórios exportados (**JSON** / **Markdown**) passam a contemplar também os achados de **Memória Ativa** e as melhorias de classificação.

### Correções & Melhorias:

- Correção na leitura e desativação de vetores de persistência em ambiente 32-bit no Windows 64-bit e melhor resolução de caminhos de drivers.
- Proteção contra sobrescrita ou falsos alertas caso a leitura do Firewall falhe durante o salvamento ou comparação do ponto seguro.
- Maior precisão na comparação de regras do Firewall (evitando conflitos entre regras com o mesmo nome) e sincronização automática ao remover aplicativos da lista de confiança.
- Redução de falsos positivos na análise de memória e bloqueio preventivo de botões de ação durante operações em andamento ou em itens de revisão manual.
- Polimento visual geral na barra de filtros, alinhamento de botões e estabilidade aprimorada ao encerrar o aplicativo.

## Verificação de Integridade & Segurança

- **Arquivo:** `AuditSys.exe`
- **SHA-256:** `25383933a56728487036f5d67a50089144b57bb7a16a5caadcffb8b87d485a85`
- **Análise VirusTotal:** [Ver relatório completo no VirusTotal](https://www.virustotal.com/gui/file/25383933a56728487036f5d67a50089144b57bb7a16a5caadcffb8b87d485a85)

Agradecemos pelo seu apoio contínuo ao AuditSys. Sua opinião é fundamental para nós. Se você tiver alguma dúvida, sugestão ou feedback, entre em contato conosco. Estamos empenhados em proporcionar a melhor experiência possível aos nossos usuários.

## [Versão 1.0.0](https://github.com/MProgramCorp/AuditSys/releases/tag/v1.0.0)

### Arquitetura

- **100% Portátil**: Executável nativo em C++20 / DirectX 11 com runtime estático embutido, sem instalador, sem dependências externas e com elevação UAC integrada para auditoria e remediação completa do sistema.

## Funcionalidades:

- **Dashboard & Saúde do Sistema**: Indicador visual circular (0–100) em tempo real separando **Ameaças Críticas** de **Avisos Informativos**, detalhamento das penalidades por módulo (Rede, Firewall, Integridade e Persistência) e exportação do relatório completo em **JSON** ou **Markdown** com um clique.
- **Tráfego de Saída (Monitor de Rede)**: Inspeção de conexões TCP/UDP (IPv4 & IPv6) com verificação de assinatura digital do executável, resolução reversa de DNS, inteligência de IP (organização, país e classificação de provedor confiável ou rede local), filtros rápidos, gerenciamento de aplicativos confiáveis (**Whitelist**), **Kill & Block** (encerra o processo e bloqueia a saída no Firewall) e **Quarentena** segura.
- **Auditoria de Firewall**: Mapeamento das regras do Windows Defender Firewall destacando regras de **Alto Risco** e **Regras Órfãs** (executáveis inexistentes no disco), com remoção individual ou limpeza rápida de órfãs.
- **Integridade & Persistência**: Auditoria de chaves `Run`/`RunOnce`, pastas **Startup**, **Tarefas Agendadas** e **Serviços** de terceiros com desativação segura; validação de módulos e DLLs carregados via Authenticode, Catálogos do Windows e **SHA-256** (com cópia rápida e atalho direto para o **VirusTotal**); além de executor integrado de reparo oficial do Windows (**SFC /scannow** e **DISM /RestoreHealth**) com progresso em tempo real e cancelamento seguro.

## Verificação de Integridade & Segurança

- **Arquivo:** `AuditSys.exe`
- **SHA-256:** `b54b2b4ac7ec9074f50e53b64773dd35a7892d4c8a83ac65865a4f5bc8272f99`
- **Análise VirusTotal:** [Ver relatório completo no VirusTotal](https://www.virustotal.com/gui/file/b54b2b4ac7ec9074f50e53b64773dd35a7892d4c8a83ac65865a4f5bc8272f99)

Agradecemos pelo seu apoio contínuo ao AuditSys. Sua opinião é fundamental para nós. Se você tiver alguma dúvida, sugestão ou feedback, entre em contato conosco. Estamos empenhados em proporcionar a melhor experiência possível aos nossos usuários.
