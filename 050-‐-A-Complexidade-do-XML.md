# Diagrama de Relações: SPEDIR → XML NFe

```mermaid
flowchart TD
    A[SPEDIR] --> B[XML NFe]
    
    B --> C{Raiz Principal}
    C --> D[NFe<br/>Documento Fiscal]
    
    D --> E[ide<br/>Identificação]
    D --> F[emit<br/>Emitente]
    D --> G[dest<br/>Destinatário]
    D --> H[det<br/>Itens]
    D --> I[total<br/>Totais]
    D --> J[transp<br/>Transporte]
    D --> K[cobr<br/>Cobrança]
    D --> L[infAdic<br/>Informações Adicionais]
    
    %% Estrutura principal
    F --> F1[Emitente Cadastrado]
    F1 --> F2[Mapeamento Campos]
    F2 --> F3["CNPJ → emit/CNPJ<br/>IE → emit/IE"]
    
    G --> G1[Cliente/Fornecedor]
    G1 --> G2[Mapeamento Campos]
    G2 --> G3["CNPJ → dest/CNPJ<br/>email → dest/email"]
    
    %% Itens - Estrutura Complexa
    H --> H1[Produto/Serviço]
    H1 --> H2[det/prod<br/>Dados do Produto]
    H1 --> H3[det/imposto<br/>Tributação]
    
    H2 --> H2A["cProd → código<br/>NCM → NCM"]
    
    H3 --> H3A[ICMS]
    H3 --> H3B[IPI]
    H3 --> H3C[PIS]
    H3 --> H3D[COFINS]
    H3 --> H3E[ISSQN]
    
    %% ICMS - CSTs
    H3A --> H3A1[ICMS00<br/>Tributada Integralmente]
    H3A --> H3A2[ICMS10<br/>Tributada com ST]
    H3A --> H3A3[ICMS20<br/>Com Redução BC]
    H3A --> H3A4[ICMS30<br/>Isenta/Não Tributada]
    H3A --> H3A5[ICMS40<br/>Isenção]
    H3A --> H3A6[ICMS51<br/>Diferimento]
    H3A --> H3A7[ICMS60<br/>ST Retida]
    H3A --> H3A8[ICMS70<br/>Com Redução + ST]
    H3A --> H3A9[ICMS90<br/>Outros]
    
    %% CSOSN - Simples Nacional
    H3A --> H3A10[ICMSSN101<br/>Crédito SN]
    H3A --> H3A11[ICMSSN201<br/>ST com Crédito]
    H3A --> H3A12[ICMSSN500<br/>ICMS Efetivo]
    H3A --> H3A13[ICMSSN900<br/>Outros SN]
    
    %% Totais
    I --> I1[ICMSTot<br/>Totais ICMS]
    I --> I2[ISSQNTot<br/>Totais ISSQN]
    I --> I3[retTrib<br/>Retenções]
    
    I1 --> I1A["vBC → Base Cálculo<br/>vICMS → Valor ICMS"]
    I2 --> I2A["vServ → Valor Serviços<br/>vISS → Valor ISS"]
    
    %% Transporte
    J --> J1[transporta<br/>Transportadora]
    J --> J2[vol<br/>Volumes]
    J --> J3[veicTransp<br/>Veículo]
    J --> J4[reboque<br/>Reboques]
    
    J2 --> J2A[lacres<br/>Lacres]
    
    %% Cobrança
    K --> K1[fat<br/>Fatura]
    K --> K2[dup<br/>Duplicatas]
    K --> K3[detPag<br/>Pagamentos]
    
    %% Informações Adicionais
    L --> L1[obsCont<br/>Observações]
    L --> L2[procRef<br/>Processos Ref.]
    
    %% Módulos Especiais
    D --> M[exporta<br/>Exportação]
    D --> N[compra<br/>Compras]
    D --> O[cana<br/>Cana-de-Açúcar]
    D --> P[infRespTec<br/>Resp. Técnico]
    
    %% Estruturas Complexas nos Itens
    H1 --> Q[DI<br/>Decl. Importação]
    Q --> Q1[adi<br/>Adições DI]
    
    H1 --> R[detExport<br/>Exportação]
    R --> R1[exportInd<br/>Exp. Indireta]
    
    H1 --> S[rastro<br/>Rastreamento]
    
    %% Links do JSON
    style C fill:#1e3a8a,color:white
    style F1 fill:#3b82f6
    style G1 fill:#3b82f6
    style H1 fill:#10b981
    style H3A fill:#f59e0b
    style I1 fill:#ef4444
    style J1 fill:#8b5cf6
    style K1 fill:#ec4899
    
    %% Legenda
    subgraph Legend
        L1[Modelo SPEDIR] --> L2[Tag XML]
        L2 --> L3[Mapeamento de Campos]
    end
```

---

## Detalhamento dos Principais Mapeamentos

### 1. **Estrutura Principal (NFe)**
```
SPEDIR.NFe.versao → infNFe/versao
SPEDIR.NFe.id → infNFe/id
SPEDIR.NFe.uf → infNFe/ide/cUF
SPEDIR.NFe.ide_numero → infNFe/ide/nNF
```

### 2. **Emitente**
```
SPEDIR.Emitente.numero_documento → emit/CNPJ
SPEDIR.Emitente.razao_social → emit/xNome
SPEDIR.Emitente.inscricao_estadual → emit/IE
SPEDIR.Emitente.endereco_cep → enderEmit/CEP
```

### 3. **Destinatário**
```
SPEDIR.Destinatario.numero_documento → dest/CNPJ|CPF
SPEDIR.Destinatario.email → dest/email
SPEDIR.Destinatario.indicador_ie → dest/indIEDest
```

### 4. **Itens (det) - Hierarquia Complexa**
```xml
<det nItem="1">
  <prod>
    <cProd>COD001</cProd>          ← SPEDIR.Produto.codigo
    <xProd>Produto Teste</xProd>   ← SPEDIR.Produto.descricao
    <NCM>12345678</NCM>           ← SPEDIR.Produto.ncm
  </prod>
  <imposto>
    <ICMS>
      <ICMS00>                    ← Depende do CST
        <CST>00</CST>             ← SPEDIR.Produto.icms_cst
        <vBC>100.00</vBC>         ← SPEDIR.ICMS00.base_calculo
        <pICMS>18.00</pICMS>      ← SPEDIR.ICMS00.aliquota
      </ICMS00>
    </ICMS>
  </imposto>
</det>
```

### 5. **ICMS por CST - Múltiplos Cenários**

```mermaid
graph LR
    A[CST/CSOSN] --> B{Mapeamento}
    
    B --> C["CST '00' → ICMS00"]
    B --> D["CST '10' → ICMS10<br/>ICMS com ST"]
    B --> E["CST '20' → ICMS20<br/>Com Redução BC"]
    B --> F["CST '30' → ICMS30<br/>Isenta"]
    B --> G["CST '40' → ICMS40<br/>Isenção"]
    B --> H["CST '51' → ICMS51<br/>Diferimento"]
    B --> I["CST '60' → ICMS60<br/>ST Retida"]
    B --> J["CST '70' → ICMS70<br/>Redução + ST"]
    B --> K["CST '90' → ICMS90<br/>Outros"]
    
    B --> L["CSOSN '101' → ICMSSN101"]
    B --> M["CSOSN '201' → ICMSSN201"]
    B --> N["CSOSN '500' → ICMSSN500"]
    B --> O["CSOSN '900' → ICMSSN900"]
    
    style C fill:#dbeafe
    style D fill:#dbeafe
    style L fill:#dcfce7
    style M fill:#dcfce7
```

### 6. **Totais - Agregação Automática**
```
SPEDIR.NFe.total_icms_base_calculo → total/ICMSTot/vBC
SPEDIR.NFe.total_icms_icms_valor → total/ICMSTot/vICMS
SPEDIR.NFe.total_icms_st_valor → total/ICMSTot/vST
```

### 7. **Transporte - Estrutura Opcional**
```
SPEDIR.NFe.frete_modalidade → transp/modFrete
SPEDIR.Transportadora.numero_documento → transp/transporta/CNPJ
SPEDIR.NFe.veiculo_placa → transp/veicTransp/placa
```

### 8. **Cobrança - Flexível**
```
SPEDIR.NFe.cobr_fatura_nro → cob/fat/nFat
SPEDIR.NFe.cobr_fatura_valor → cob/fat/vLiq
SPEDIR.Duplicatas.nro → cob/dup/nDup
```

---

## Hierarquia Completa do XML

```mermaid
flowchart TD
    XML[NFe.xml] --> InfNFe[infNFe]
    
    InfNFe --> Ide[ide]
    InfNFe --> Emit[emit]
    InfNFe --> Dest[dest]
    InfNFe --> Det[det]
    InfNFe --> Total[total]
    InfNFe --> Transp[transp]
    InfNFe --> Cobr[cobr]
    InfNFe --> InfAdic[infAdic]
    
    %% Ide
    Ide --> CUF[cUF]
    Ide --> CNF[cNF]
    Ide --> NatOp[natOp]
    Ide --> Mod[mod]
    Ide --> Serie[serie]
    Ide --> NNF[nNF]
    
    %% Det - Estrutura Aninhada
    Det --> Prod[prod]
    Det --> Imposto[imposto]
    
    Prod --> CProd[cProd]
    Prod --> XProd[xProd]
    Prod --> NCM[NCM]
    Prod --> CFOP[CFOP]
    
    Imposto --> ICMS[ICMS]
    Imposto --> IPI[IPI]
    Imposto --> PIS[PIS]
    Imposto --> COFINS[COFINS]
    Imposto --> ISSQN[ISSQN]
    
    ICMS --> ICMSXX[ICMS*<br/>Depende do CST]
    
    %% Total
    Total --> ICMSTot[ICMSTot]
    Total --> ISSQNTot[ISSQNTot]
    Total --> RetTrib[retTrib]
    
    %% Módulos Condicionais
    InfNFe --> Avulsa[avulsa]
    InfNFe --> Exporta[exporta]
    InfNFe --> Compra[compra]
    InfNFe --> Cana[cana]
    InfNFe --> InfRespTec[infRespTec]
```

---

## Fluxo de Transformação SPEDIR → XML

```mermaid
sequenceDiagram
    participant S as SPEDIR
    participant M as Mapper
    participant X as XML Generator
    participant V as Validator
    
    S->>M: Dados SPEDIR Completos
    Note over M: Aplica mapeamento JSON
    
    M->>X: Estrutura XML Mapeada
    X->>X: Monta hierarquia XML
    X->>X: Aplica formatação campos
    
    X->>V: XML Gerado
    V->>V: Valida contra XSD SEFAZ
    V->>V: Valida regras de negócio
    
    alt Validação OK
        V->>S: ✅ XML Válido
        S->>S: Assina digitalmente
    else Erros
        V->>S: ❌ Erros de validação
        S->>S: Corrige automaticamente
    end
```

---

## Regras de Mapeamento Complexas

### 1. **Mapeamento Condicional por CST**
```python
def map_icms_by_cst(cst: str, product_data: dict) -> str:
    mapping = {
        "00": "ICMS00",
        "10": "ICMS10",
        "20": "ICMS20",
        "30": "ICMS30",
        "40": "ICMS40",
        "51": "ICMS51",
        "60": "ICMS60",
        "70": "ICMS70",
        "90": "ICMS90",
        "101": "ICMSSN101",
        "201": "ICMSSN201",
        "500": "ICMSSN500",
        "900": "ICMSSN900"
    }
    return mapping.get(cst, "ICMS00")  # Default
```

### 2. **Campos Opcionais e Condicionais**
- `transporta/CNPJ` só existe se `transp/modFrete != 9`
- `dest/CPF` só existe se `dest/indIEDest = 9` (Consumidor Final)
- `ICMSUFDest` só para operações interestaduais

### 3. **Valores Calculados vs. Informados**
```
# Calculados automaticamente:
total/ICMSTot/vProd = Σ(det/prod/vProd)
total/ICMSTot/vICMS = Σ(det/imposto/ICMS/ICMS*/vICMS)

# Informados manualmente:
infNFe/ide/cNF = Código numérico aleatório
```

