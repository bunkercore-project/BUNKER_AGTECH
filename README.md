# BUNKER_AGTECH — Soberania Agroprodutiva & Telemetria Rural Governada (Nível L0)

> **Ecossistema BUNKER_CORE™** · Infraestrutura Cognitiva, Energética e Tecnológica Permanente  
> Portal Constitucional Público: [bunkercore.com.br](https://bunkercore.com.br) · Pacote Canônico: `bunkercore-project/bunker-core`

---

## 1. Identificação Oficial do Módulo

| Campo | Especificação Canônica |
| :--- | :--- |
| **Módulo / Repositório** | `bunkercore-project/BUNKER_AGTECH` |
| **Camadas Arquiteturais (`BUNKER-002`)** | **Camada 1 — Recursos Naturais** e **Camada 7 — Automação** (*Continuidade material e ações físicas repetíveis*) |
| **Domínio Permanente (`BUNKER-000`)** | `200 Production` (em integração com `100 Survival` e `300 Energy`) |
| **Documento Fundacional de Referência** | `BUNKER-007 — AGRO FRAMEWORK` (em consonância com `BUNKER-006 — ENERGY FRAMEWORK`) |
| **Nível de Publicação** | `L0_PUBLIC_READONLY` (Sanitizado conforme `ADR-012`) |

---

## 2. Escopo Arquitetural

O **`BUNKER_AGTECH`** materializa a **Lei da Soberania Produtiva (`BUNKER-007`)** para produção rural resiliente, telemetria local e gestão operacional independente de plataformas em nuvem:

- **Hierarquia Agroprodutiva Oficial (`BUNKER-007` / Art. IV)**:  
  `Água → Solo → Sementes → Produção → Armazenamento → Distribuição`
- **Domínios Agrícolas Permanentes (`BUNKER-007` / Art. V)**:  
  `Agriculture`, `Irrigation`, `Seeds`, `Soil`, `Livestock`, `Agroforestry`, `Storage` e `Processing`.
- **Integração Energética (`BUNKER-006`)**: Operação condicionada à **Lei da Prioridade Energética** (`Solar → MPPT → LiFePO4 → Barramento Principal → Inversor → Cargas Classe A/B/C`).
- **Telemetria & Apoio Agronômico**: Integração offline-first com telemetria local (`ESP32`, `MQTT`, sensores de campo) e suporte analítico do `AGRO_AGENT` / `ISAak™`.

---

## 3. Contratos Operacionais e Governança (`ADR-001` a `ADR-015`)

- **Operação Offline-First (`ADR-001`)**: Redes de sensores e painéis operacionais projetados para funcionar integralmente em rede local isolada, sem dependência de internet.
- **Intertravamento Físico & Human Gate (`BUNKER-007` / `ADR-002` / `ADR-008`)**: Toda automação agrícola ou acionamento de campo exige limites físicos definidos, intertravamento de segurança, estado seguro (*fail-safe*) e confirmação humana explícita para ações críticas.
- **Ferramentas Tipadas & Validação `Gate-004` (`ADR-007`)**: Comandos e registros operacionais seguem contratos tipados e sanitizados, sem exposição de shell genérico na Web.
- **Sanitização Pública (`ADR-012`)**: Este repositório público não contém coordenadas privadas de propriedades, IPs internos (RFC 1918), credenciais de brokers MQTT, tokens ou caminhos absolutos locais.
- **Evidência & Preservação (`ADR-010` / `ADR-014`)**: Registros agronômicos e históricos operacionais seguem preservação restaurável sob a Regra `3-2-1+`.

---

## 4. Módulos e Documentos Integrados

| Artefato | Tipo | Escopo Funcional |
| :--- | :--- | :--- |
| `docs/ACA_NODE_V2.1_SPEC.md` | Especificação Técnica (`ADR-012`) | Sistema Anel Climático do Araguaia v2.1 no NODE (`GOES-19`, filtro espacial anti-bigorna `grad >= 2.5 °C/px` e auditoria *Ground Truth*) |
| `docs/BUNKER-007_AGRO_FRAMEWORK.md` | Documento Fundacional (23 Artigos) | Hierarquia agroprodutiva, domínios agrícolas, automação governada e soberania produtiva |
| `docs/BUNKER-006_ENERGY_FRAMEWORK.md` | Documento Fundacional (24 Artigos) | Lei da Prioridade Energética, cadeia `Solar → MPPT → LiFePO4 → Inversor` e classificação de cargas `Classe A/B/C` |

---

## 5. Referências Cruzadas

- **Portal Constitucional & Simulador `PROMETHEUS` / `Gate-004`**: [https://bunkercore.com.br](https://bunkercore.com.br)
- **Documentos Fundacionais (`BUNKER-000` a `BUNKER-011`) e Manifestos SHA-256**: `bunkercore-project/bunker-core`
- **Licença**: Apache-2.0 (alinhada ao pacote canônico L0).