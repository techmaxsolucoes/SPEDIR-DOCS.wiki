# Produtos, Serviços e suas Complexidades Tributárias

A estrutura tributária brasileira impõe uma camada significativa de complexidade na gestão de produtos e serviços, especialmente no contexto da Nota Fiscal Eletrônica. O SPEDIR aborda esta complexidade através de uma modelagem que categoriza as obrigações fiscais em cinco dimensões principais, cada uma com suas regras específicas de cálculo e validação.

## Dimensões da Tributação

```mermaid
flowchart TD
    A[Produto/Serviço] --> B{Análise Fisca}
    
    B --> C[ICMS/ICMS-ST]
    B --> D[IPI]
    B --> E[PIS/COFINS]
    B --> F[CBS/IBS<br>Futuro Sistema Tributário]
    B --> G[ISSQN]
    
    C --> C1[CST ICMS]
    C --> C2[Modalidade Tributação]
    C --> C3[CFOP por UF]
    C --> C4[% Reduções/Alíquotas]
    
    D --> D1[Situação Tributária]
    D --> D2[Tipo de Cálculo]
    D --> D3[Enquadramento]
    
    E --> E1[Situação Tributária]
    E --> E2[Tipo de Cálculo]
    E --> E3[Alíquota]
    
    F --> F1[CST CBS/IBS]
    F --> F2[Classificação Tributária]
    F --> F3[Alíquotas por UF]
    
    G --> G1[Lista de Serviços<br>LC 116/2003]
    G --> G2[Município de Incidência]
    G --> G3[Alíquota Municipal]
    
    %% Estilos
    style C fill:#e3f2fd
    style D fill:#f3e5f5
    style E fill:#e8f5e8
    style F fill:#fff3e0
    style G fill:#ffebee
```

## Estrutura de Campos por Dimensão Tributária

### 1. Dados Básicos do Produto
- **Código e Descrição**: Identificação única e descrição fiscal
- **NCM (Nomenclatura Comum do Mercosul)**: Classificação essencial para tributação
- **Unidades Comercial, Tributável e de Armazenamento**: Controles de conversão
- **Códigos EAN**: Identificação global do produto

### 2. ICMS - Imposto sobre Circulação de Mercadorias
| Campo | Finalidade | Complexidade |
|-------|------------|--------------|
| **CST ICMS** | Situação tributária (00-99) | Define tratamento básico do imposto |
| **Modalidade** | Margem valor agregado, Pauta, etc. | Determina base de cálculo |
| **CFOP (NFe/Interestadual)** | Natureza da operação | Varia por UF e tipo de operação |
| **% Redução BC** | Reduções autorizadas por lei | Específico por produto/estado |
| **Alíquota** | Percentual de incidência | Difere por estado e produto |

**Particularidade**: Configurações separadas para:
- Contribuintes vs Não Contribuintes
- Operações Internas vs Interestaduais
- NFCe (Nota Fiscal ao Consumidor Eletrônico)

### 3. ICMS-ST (Substituição Tributária)
| Campo | Finalidade |
|-------|------------|
| **CST ICMS-ST** | Situação na substituição tributária |
| **Modalidade BC ST** | Como calcular a base de substituição |
| **% MVA Ajustado** | Margem de Valor Agregado |
| **Alíquota ICMS-ST** | Percentual para cálculo do ST |
| **CFOP ST** | Natureza da operação com ST |

### 4. IPI - Imposto sobre Produtos Industrializados
| Campo | Finalidade | Observação |
|-------|------------|------------|
| **Situação Tributária** | Isento, tributado, etc. | Define se há incidência |
| **Tipo de Cálculo** | Porcentagem, valor por unidade | Diferentes métodos |
| **Alíquota** | Percentual ou valor fixo | |
| **Enquadramento** | Código específico por produto | Requer cadastro especial |

### 5. PIS/COFINS - Contribuições Sociais
| Campo | PIS | COFINS |
|-------|-----|---------|
| **Situação Tributária** | 01-99 | 01-99 |
| **Tipo de Cálculo** | % ou R$/unid. | % ou R$/unid. |
| **Alíquota** | Varia por regime | Varia por regime |
| **Substituição Tributária** | PIS-ST | COFINS-ST |

### 6. CBS/IBS - Futuro Sistema Tributário
| Campo | Finalidade |
|-------|------------|
| **CST CBS/IBS** | Situação no novo sistema |
| **Classificação Tributária** | Categorização da mercadoria |
| **Alíquotas** | CBS federal e IBS estadual |
| **% Diferimento/Redução** | Benefícios transitórios |

### 7. ISSQN - Imposto sobre Serviços
| Campo | Finalidade |
|-------|------------|
| **Lista de Serviços** | LC 116/2003, item específico |
| **Município de Incidência** | Local da prestação |
| **Alíquota** | Definida por município |

## Modelo de Implementação no SPEDIR

```mermaid
flowchart LR
    A[Item Mestre<br>ERPNext] --> B[Perfil Fiscal SPEDIR]
    
    B --> C{Cenário da Operação}
    
    C --> D[UF Origem/Destino]
    C --> E[Tipo Contribuinte]
    C --> F[Finalidade NFe/NFCe]
    C --> G[Regime Tributário]
    
    D --> H[Config. Específica por UF]
    E --> H
    F --> H
    G --> H
    
    H --> I[Campos Aplicáveis]
    
    I --> J{Cálculo Automático}
    J --> K[ICMS/ICMS-ST]
    J --> L[IPI]
    J --> M[PIS/COFINS]
    J --> N[CBS/IBS]
    J --> O[ISSQN]
    
    K --> P[XML NFe]
    L --> P
    M --> P
    N --> P
    O --> P
```

## Abordagem do SPEDIR para Complexidade

1. **Separação de Responsabilidades**:
   - Dados básicos do produto permanecem no Item do ERPNext
   - Configurações fiscais específicas no Perfil Fiscal SPEDIR

2. **Herança Inteligente**:
   - Configurações padrão por NCM/CFOP
   - Sobrescritas por produto específico
   - Exceções por estado/região

3. **Validação Contextual**:
   - Campos habilitados/desabilitados conforme cenário
   - Regras de obrigatoriedade dinâmicas
   - Alertas para configurações inconsistentes

4. **Histórico de Alterações**:
   - Rastreamento de mudanças nas alíquotas
   - Versionamento das configurações fiscais
   - Auditoria completa para fiscalização

Esta estrutura permite que empresas gerenciem milhares de produtos com diferentes tratamentos fiscais sem comprometer a conformidade ou a performance do sistema. A complexidade é abstraída através de regras bem definidas, enquanto a interface do usuário mantém-se focada nas configurações relevantes para cada operação específica.

## UI/UX - Produtos e Serviços

### UI/UX - Produtos e Serviços : Dados Gerais
<img width="1830" height="629" alt="image" src="https://github.com/user-attachments/assets/72efdc73-13ad-4baa-8f2c-5dea91596fd0" />


### UI/UX - Produtos e Serviços : Dados do ICMS

<img width="1854" height="2582" alt="image" src="https://github.com/user-attachments/assets/8ffcdfb4-c59d-4cf2-a5c0-bc4e0a521cde" />


#### UI/UX - Produtos e Serviços : Dados do ICMS Interestadual
<img width="1728" height="495" alt="image" src="https://github.com/user-attachments/assets/cdf317ba-2490-4710-9307-a5f35ba0d143" />


### - UI/UX - Produtos e Serviços : Dados do ICMS ST
<img width="1854" height="1916" alt="image" src="https://github.com/user-attachments/assets/3f7a4fc6-3b7d-4220-bc4b-ef5fb644a4fd" />


### - UI/UX - Produtos e Serviços : Dados do IPI

<img width="1854" height="963" alt="image" src="https://github.com/user-attachments/assets/2415ac9e-421f-4a23-9166-e576a49623cd" />


### - UI/UX - Produtos e Serviços : Dados do PIS
<img width="1854" height="963" alt="image" src="https://github.com/user-attachments/assets/c94f1380-aecc-4acb-b1d7-6955e2f1942e" />


### - UI/UX - Produtos e Serviços : Dados do COFINS
<img width="1854" height="963" alt="image" src="https://github.com/user-attachments/assets/54add5bc-846c-493e-a700-9d40d77e01d6" />


### - UI/UX - Produtos e Serviços : Dados da CBS/IBS (Reforma Tributária)
<img width="1854" height="2682" alt="image" src="https://github.com/user-attachments/assets/671f9578-6abc-45fd-8894-9c0c7d8fa6f4" />


### - UI/UX - Produtos e Serviços : Dados do ISSQN (Imposto sobre Serviços de Qualquer Natureza)
<img width="1854" height="963" alt="image" src="https://github.com/user-attachments/assets/eac9f1bb-77fb-45ec-b295-2ba9837999c8" />


### - UI/UX - Produtos e Serviços : Dados do II (Imposto de Importação)

<img width="1854" height="963" alt="image" src="https://github.com/user-attachments/assets/32bfdd5d-4869-4295-88ae-ab3eed5e6a63" />


