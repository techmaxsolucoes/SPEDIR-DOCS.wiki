# A Nota Fiscal Eletrônica: Estrutura e Complexidade

A Nota Fiscal Eletrônica brasileira representa muito mais que um simples documento fiscal - é um registro multidimensional que consolida informações comerciais, tributárias, logísticas e contábeis em uma estrutura única e validada pela Receita Federal. O SPEDIR gerencia esta complexidade através de uma organização modular que reflete os blocos definidos no esquema oficial da NFe.

## Estrutura Modular da NFe

```mermaid
flowchart TD
    A[Nota Fiscal Eletrônica] --> B[Bloco 1: Identificação]
    A --> C[Bloco 2: Emitente/Destinatário]
    A --> D[Bloco 3: Produtos/Serviços]
    A --> E[Bloco 4: Totais]
    A --> F[Bloco 5: Transporte]
    A --> G[Bloco 6: Cobrança]
    A --> H[Bloco 7: Informações Adicionais]
    
    B --> B1[Modelo/Série/Número]
    B --> B2[Datas Emissão/Saída]
    B --> B3[Finalidade/Processo]
    B --> B4[Chave/Protocolo]
    
    C --> C1[Emitente Cadastrado]
    C --> C2[Destinatário Cliente]
    C --> C3[Indicadores: Presencial, Intermediador]
    
    D --> D1[Tabela de Itens]
    D --> D2[Detalhes Fiscais por Item]
    D --> D3[Informações Importação]
    
    E --> E1[Totais Tributários]
    E --> E2[Retenções Fiscais]
    E --> E3[FCP/ICMS-ST]
    
    F --> F1[Modalidade Frete]
    F --> F2[Transportadora]
    F --> F3[Volumes/Veículos]
    F --> F4[Endereços Retirada/Entrega]
    
    G --> G1[Duplicatas]
    G --> G2[Meio Pagamento]
    G --> G3[Dados Fatura]
    
    H --> H1[Processos Referenciados]
    H --> H2[Observações Fisco/Contribuinte]
    H --> H3[Autorizados Download]
    
    style B fill:#e3f2fd
    style C fill:#f3e5f5
    style D fill:#e8f5e8
    style E fill:#fff3e0
    style F fill:#ffebee
    style G fill:#e0f2f1
    style H fill:#fce4ec
```

## Campos Críticos e Suas Funções

### 1. Identificação e Controle (Bloco 1)
| Campo | Obrigatoriedade | Função |
|-------|----------------|---------|
| **Modelo (55/65)** | Obrigatório | NFe (55) ou NFCe (65) |
| **Série** | Obrigatório | Controle sequencial por emitente |
| **Número** | Obrigatório | Sequência única por série |
| **Chave de Acesso** | Gerada automaticamente | Identificador único de 44 dígitos |
| **Finalidade Emissão** | Obrigatório | Normal, complementar, ajuste, devolução |
| **Processo Emissão** | Obrigatório | Aplicativo próprio, avulsa, SCAN |

### 2. Emitente e Destinatário (Bloco 2)
| Campo | Contexto | Impacto |
|-------|----------|---------|
| **Emitente** | Sempre preenchido | Entidade cadastrada com dados fiscais completos |
| **Destinatário** | Exceto NFCe | Cliente/Fornecedor com dados fiscais |
| **Consumidor Final** | Determina tratamento | Altera cálculo e informação de tributos |
| **Indicador Presencial** | NFCe | NF-e em operação presencial (1) ou não presencial (0) |
| **Indicador Intermediador** | Marketplace | Identifica operações via intermediadores |

### 3. Produtos e Serviços (Bloco 3)
| Campo | Complexidade | Observação |
|-------|--------------|------------|
| **Tabela de Itens** | Dinâmica | Inclui NCM, CFOP, quantidades, valores unitários |
| **Informações Fiscais por Item** | Alta | CST, alíquotas, reduções, cálculos específicos |
| **Declarações de Importação** | Específica | Para produtos importados, com adições detalhadas |

### 4. Totais Tributários (Bloco 4)
| Grupo | Campos Principais | Finalidade |
|-------|------------------|------------|
| **Totais Gerais** | Valor Bruto, Descontos, Líquido | Base para cálculos tributários |
| **ICMS** | Base Cálculo, Valor, Desonerado | Imposto estadual principal |
| **ICMS-ST** | Base Cálculo ST, Valor ST | Substituição tributária |
| **PIS/COFINS** | Totais e Retenções | Contribuições federais |
| **ISSQN** | Total ISS | Para operações com serviços |
| **Retenções** | IRRF, CSLL, Previdência | Impostos retidos na fonte |
| **FCP** | Fundo de Combate à Pobreza | Adicional ao ICMS |

### 5. Transporte (Bloco 5)
| Componente | Campos | Observações |
|------------|--------|-------------|
| **Modalidade Frete** | 0-9 | Por conta do emitente, destinatário, etc. |
| **Transportadora** | Dados completos | Opcional conforme modalidade |
| **Volumes** | Quantidade, espécie, peso | Detalhamento da carga |
| **Veículo** | Placa, RNTC, UF | Identificação do transportador |
| **Endereços** | Retirada/Entrega diferenciados | Para operações especiais |
| **Retenção ICMS Transporte** | Cálculo específico | Para determinadas operações |

### 6. Cobrança (Bloco 6)
| Elemento | Finalidade | Detalhamento |
|----------|------------|--------------|
| **Duplicatas** | Parcelamento | Número, vencimento, valor |
| **Meio Pagamento** | Forma de pagamento | À vista, parcelado, outros |
| **Dados da Fatura** | Consolidação | Para faturamento agrupado |

### 7. Informações Adicionais (Bloco 7)
| Tipo | Conteúdo | Público-alvo |
|------|----------|--------------|
| **Informações Fisco** | Dados obrigatórios | Exclusivo para autoridades fiscais |
| **Informações Contribuinte** | Observações comerciais | Para o destinatário da nota |
| **Processos Referenciados** | Numerações anteriores | Para notas complementares/ajuste |
| **Autorizados Download** | CNPJ/CPF autorizados | Pessoas autorizadas a baixar XML |
| **Responsável Técnico** | Profissional habilitado | Para sistemas de emissão própria |

## Fluxo de Validação no SPEDIR

```mermaid
flowchart LR
    A[Início da NFe] --> B{Validação Emitente}
    B --> C{Validação Destinatário}
    C --> D{Validação Produtos}
    D --> E{Cálculos Tributários}
    E --> F{Validação Totais}
    F --> G{Montagem XML}
    G --> H[Assinatura Digital]
    H --> I[Transmissão SEFAZ]
    I --> J{Retorno SEFAZ}
    J --> K[✅ Autorizada]
    J --> L[❌ Rejeitada]
    
    style K fill:#d4edda
    style L fill:#f8d7da
```

## Abordagem do SPEDIR para Gestão da NFe

1. **Preenchimento Inteligente**:
   - Campos derivados automaticamente (chave, protocolo, digito verificador)
   - Validações em tempo real durante a digitação
   - Sugestões baseadas em histórico e configurações

2. **Cálculo Automático**:
   - Totais calculados dinamicamente a partir dos itens
   - Tributação aplicada conforme perfis fiscais
   - Consistência entre valores unitários e totais

3. **Gestão de Estados**:
   - Rastreamento completo do ciclo de vida (rascunho, validada, autorizada, cancelada, inutilizada)
   - Controle de séries e numerações
   - Histórico de alterações e eventos

4. **Integração Multimodal**:
   - Emissão direta para SEFAZ
   - Geração automática de DANFE
   - Sincronização com módulos contábeis e de estoque
   - Exportação para sistemas terceiros

Esta estrutura garante que cada NFe gerada pelo SPEDIR não apenas atenda aos requisitos legais, mas também sirva como fonte confiável para todos os processos subsequentes da empresa - da contabilidade ao controle gerencial. A complexidade é gerenciada através de interfaces contextuais que apresentam apenas os campos relevantes para cada tipo de operação, simplificando o trabalho do usuário sem comprometer a conformidade.


## UI/UX

### UI/UX - Dados Básicos da Nota

<img width="1920" height="1438" alt="image" src="https://github.com/user-attachments/assets/9b350170-05a2-4574-a8c9-9d7c5fa73e6e" />

### UI/UX - Dados do Produtos/Serviços e Totais da Nota
<img width="1920" height="1079" alt="image" src="https://github.com/user-attachments/assets/3020c7f3-89d4-4a84-a651-90e504714983" />

### UI/UX - Dados de Entrega e Transporte da Nota
<img width="1920" height="1801" alt="image" src="https://github.com/user-attachments/assets/bde5cd21-c312-470c-9980-1b657f37427b" />

### UI/UX - Dados de Faturamento da Nota

<img width="1898" height="466" alt="image" src="https://github.com/user-attachments/assets/7dd7acea-e9b6-43df-ba15-38c02d57d08a" />

### UI/UX - Dados de Importação da Nota

<img width="1890" height="639" alt="image" src="https://github.com/user-attachments/assets/35ed2ed1-d835-4262-91a2-2c549bb9df8f" />

### UI/UX - Informações Adicionais e ao Fisco
<img width="1920" height="2070" alt="image" src="https://github.com/user-attachments/assets/e9ccade4-6f1a-4382-8355-43f28309e4c4" />



