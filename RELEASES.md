# Releases

## [Versão 1.0.0](https://github.com/MProgramCorp/AuditSys/releases/tag/v1.0.0)
*Versão mais recente do ProcessLock*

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
