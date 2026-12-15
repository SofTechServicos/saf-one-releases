# SAF-ONE — Política de Privacidade (LGPD) e Atualização Remota OTA

> **Documento Técnico para Equipes de TI, Segurança da Informação e Encarregado de Dados (DPO)**

---

## 1. Princípio Fundamental: Separação Física Código × Dados

O ecossistema **SAF-ONE** foi arquitetado em duas camadas isoladas no servidor local do hospital:

| Camada | Diretórios | Conteúdo | Tocada pelo Atualizador OTA? |
| :--- | :--- | :--- | :---: |
| **Código de Aplicação** | `engine-datasus/`, `gateway-web/`, `launcher/`, `scripts/` | Regras de negócio, parsers DATASUS, interface web e utilitários | ✅ **Sim** (somente após validação criptográfica) |
| **Cofre de Dados & Config Local** | `data/` e `config/` | Bancos SQLite do hospital, prontuários, CNS, AIHs, credenciais e `license.key` | 🚫 **NUNCA** (bloqueio físico no motor OTA) |

---

## 2. Garantias Arquiteturais de Conformidade com a LGPD (Lei nº 13.709/2018)

1. **Arquitetura Estreitamente Unidirecional (*Pull-Only*):**
   - O servidor do hospital realiza exclusivamente requisições **HTTPS `GET`** de saída (porta `443`) para ler um manifesto público estático (`manifest.json`) e baixar pacotes assinados de código.
   - **Nenhuma porta de entrada** precisa ser aberta no firewall do hospital e **não existe nenhum endpoint `POST`/`PUT`** enviando registros assistenciais, financeiros ou cadastrais para servidores externos.
2. **Zero Egressão de Dados Sensíveis (PHI / PII):**
   - Durante a verificação de versão, o sistema consulta apenas metadados locais (`versao_atual`, `canal` e `license_id`) sem transmitir CNS, CPF, nomes de pacientes, números de AIH/APAC, valores faturados, laudos ou logs clínicos.
3. **Verificação Criptográfica Dupla (`SHA-256` + `Ed25519`):**
   - Cada pacote de atualização somente-código (`saf-one-code-vX.Y.Z.zip`) e cada pacote de regras SUS (`rules_pack.json`) é validado antes da extração contra:
     1. Hash criptográfico **`SHA-256`** íntegro;
     2. Assinatura digital assimétrica **`Ed25519`** verificada pela chave pública local `config/license_public.pem`.
   - Adicionalmente, o descompactador OTA rejeita qualquer entrada ZIP que contenha `..` (*path traversal*), caminhos absolutos, extensões de banco/chave (`.db`, `.key`, `.pem`, `.gdb`, `.fdb`) ou caminhos que apontem para `data/` ou `config/`.
4. **Controle Explícito pelo Administrador Local & Rollback Automático:**
   - Nenhuma atualização de código é aplicada sem o clique expresso de um usuário com perfil **`ADMIN`** no painel interno do hospital.
   - Antes de aplicar qualquer pacote, o sistema gera um snapshot de segurança em `data/_ota_rollback/rollback_*.zip` permitindo reversão imediata com 1 clique.
5. **Trilha de Auditoria Completa (`data/logs/update_audit.log`):**
   - Toda verificação, aplicação de regras, atualização de código ou rollback grava registro imutável em formato JSONL contendo data/hora, usuário local responsável, versão anterior → nova, `SHA-256` e resultado da validação `Ed25519`.
6. **Operação 100% Offline (*Air-Gapped*) Opcional:**
   - Hospitais sem acesso à internet podem desabilitar a checagem remota e importar pacotes `.zip` assinados diretamente via navegador na aba **Conectores, Bancos & Licença**, utilizando exatamente o mesmo motor de validação criptográfica e rollback.
