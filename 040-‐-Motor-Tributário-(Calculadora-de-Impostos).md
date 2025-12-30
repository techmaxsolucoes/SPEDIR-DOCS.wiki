# Motor Tributário SPEDIR: Cálculo Precisa de Impostos Brasileiros

O Motor Tributário do SPEDIR é o núcleo de processamento matemático que implementa as complexas regras de cálculo dos impostos brasileiros com precisão absoluta, garantindo conformidade com a legislação fiscal e consistência em todos os cenários operacionais.

## Arquitetura do Motor Tributário

```mermaid
flowchart TD
    A[Produto/Serviço<br>+ Dados da Operação] --> B{Motor Tributário SPEDIR}
    
    B --> C{Determinação do Regime}
    C --> D[Simples Nacional<br>CSOSN 101-900]
    C --> E[Regime Normal<br>CST 00-99]
    C --> F[Futuro Sistema<br>CBS/IBS]
    
    D --> G[Calculadora CSOSN]
    E --> H[Calculadora ICMS/CST]
    F --> I[Calculadora CBS/IBS]
    
    G --> J[Cálculos Específicos<br>Créditos, ST, Efetivo]
    H --> K[Cálculos Completos<br>Base, Alíquotas, Reduções]
    I --> L[Cálculos Futuros<br>Base Limpa, Diferimento]
    
    J --> M[Consolidação de Resultados]
    K --> M
    L --> M
    
    M --> N[Resultado Tributário<br>Base + Valores + Percentuais]
    
    N --> O[Validação de Consistência]
    O --> P[✅ Resultado Válido]
    O --> Q[❌ Correção Necessária]
    
    style B fill:#1e3a8a,color:white
    style D fill:#1e40af,color:white
    style E fill:#1d4ed8,color:white
    style F fill:#3b82f6,color:white
    style P fill:#16a34a,color:white
    style Q fill:#dc2626,color:white
```

## Componentes Principais do Motor

### 1. **Calculadora ICMS (CST 00-99)**
Gerencia os 99 códigos de situação tributária do ICMS com todas as variações:

```python
class MotorTributarioCalculator:
    def calcula_icms(self, product: dict, tipo_desconto: str = "Incondicional") -> dict:
        # Implementação precisa das regras do ICMS
        # - Base de cálculo: valor × quantidade + frete + seguro + outras
        # - Descontos: condicionais vs. incondicionais
        # - Reduções de base específicas por produto
        # - Alíquotas diferenciadas por UF
        pass
```

**CSTs Complexos Especiais:**
- **CST 10**: Substituição tributária com MVA
- **CST 20**: Com redução de base de cálculo
- **CST 30**: Isenção ou não incidência
- **CST 40/41/50**: Isenção, suspensão, diferimento
- **CST 51**: Diferimento parcial/total
- **CST 60**: ICMS retido anteriormente
- **CST 70**: Redução + substituição tributária
- **CST 90**: Outras obrigações

### 2. **Calculadora CSOSN (Simples Nacional)**
Implementa as regras específicas do Simples Nacional:

```python
    def calcula_csosn(self, product: dict, csosn_type: str, tipo_desconto: str = "Incondicional") -> dict:
        # CSOSN 101: Tributada pelo Simples Nacional com permissão de crédito
        # CSOSN 102: Tributada pelo Simples Nacional sem permissão de crédito
        # CSOSN 201: Substituição tributária com permissão de crédito
        # CSOSN 202/203: Substituição tributária sem permissão de crédito
        # CSOSN 900: Outras operações
        pass
```

### 3. **Calculadora ICMS-ST (Substituição Tributária)**
Processa os cálculos complexos da substituição tributária:

```python
    def calcula_icms_st(self, product: dict, tipo_desconto: str = "Incondicional") -> dict:
        # Base de cálculo ST = (Valor + IPI) × (1 + MVA%)
        # Reduções específicas para ST
        # Cálculo do valor da ST: Base ST × Alíquota ST - ICMS próprio
        pass
```

### 4. **Calculadora PIS/COFINS**
Implementa as múltiplas formas de cálculo:

```python
    def calcula_pis(self, product: dict, tipo_desconto: str = "Incondicional") -> dict:
        # Três modalidades principais:
        # 1. Por alíquota (percentual sobre base)
        # 2. Por valor unitário (R$/unidade)
        # 3. Não cumulativo (créditos e débitos)
        
    def calcula_cofins(self, product: dict, tipo_desconto: str = None) -> dict:
        # Mesmas modalidades do PIS
        # Dedução de ICMS da base quando aplicável
```

### 5. **Calculadora IPI**
Gerencia os regimes específicos do IPI:

```python
    def calcula_ipi(self, product: dict, tipo_desconto: str = "Incondicional") -> dict:
        # Cálculo por alíquota ou valor específico
        # Inclusão/exclusão de IPI na base de cálculo do ICMS
        # Regimes especiais: suspensão, isenção, não incidência
```

### 6. **Calculadora FCP (Fundo de Combate à Pobreza)**
```python
    def calcula_fcp(self, product: dict, tipo_desconto: str = "Incondicional") -> dict:
        # Cálculo do FCP sobre operações internas
        # FCP-ST sobre substituição tributária
        # Rateio entre UF de origem e destino
```

### 7. **Calculadora CBS/IBS (Sistema Futuro)**
```python
    def calcula_cbs(self, product: dict, tipo_desconto: str = None) -> dict:
        # Base limpa: subtotal - PIS - COFINS - ICMS
        # Alíquotas efetivas considerando reduções
        # Diferimento específico
        
    def calcula_ibs(self, product: dict, tipo_desconto: str = "Incondicional") -> dict:
        # IBS Estadual (UF) e Municipal separados
        # Reduções específicas por município
```

## Algoritmos de Cálculo Complexos

### 1. **Base de Cálculo com Descontos**
```python
def calcula_base_de_calculo(valor, quantidade, frete, seguro, outras, desconto, tipo_desconto):
    base = valor * quantidade + frete + seguro + outras
    
    # Desconto condicional ADICIONA à base (para cálculo)
    # Desconto incondicional SUBTRAI da base
    if tipo_desconto == "Condincional":
        base += desconto
    else:
        base -= desconto
    
    return base
```

### 2. **ICMS por Dentro (Base Por Dentro)**
```python
def calcula_icms_por_dentro(subtotal, aliquota, reducao_percentual):
    """
    Cálculo especial para CST 20/70 com redução de base
    Fórmula: ((Subtotal × (1 - (Aliquota × (1 - Redução)))) / (1 - Aliquota)) - Subtotal
    """
    if reducao_percentual:
        return ((subtotal * (1 - (aliquota * (1 - (reducao_percentual / 100.0)))) 
                 / (1 - aliquota)) - subtotal)
    else:
        return (subtotal / (1 - aliquota)) * aliquota
```

### 3. **Substituição Tributária com MVA**
```python
def calcula_icms_st(base_operacao, valor_ipi, desconto, tipo_desconto, 
                   perc_mva, perc_reducao_st, perc_icms_st, icms_proprio):
    # Base inicial inclui IPI
    base_st = base_operacao + valor_ipi
    
    # Aplica desconto conforme tipo
    if tipo_desconto == "Condincional":
        base_st += desconto
    else:
        base_st -= desconto
    
    # Redução específica para ST
    if perc_reducao_st:
        base_st = base_st - (base_st * (perc_reducao_st / 100.0))
    
    # Aplica Margem de Valor Agregado
    base_st = base_st * (1 + perc_mva / 100.0)
    
    # Valor da ST = (Base ST × Alíquota ST) - ICMS Próprio
    valor_st = base_st * (perc_icms_st / 100.0) - icms_proprio
    
    return valor_st
```

### 4. **Cálculo Monofásico (Combustíveis)**
```python
def calcula_icms_monofasico(quantidade, aliquota_ad_rem, 
                           perc_reducao, perc_biodiesel, perc_originario):
    """
    Cálculo específico para combustíveis (CST 02, 15, 53, 61)
    - Alíquota por unidade (ad rem)
    - Reduções específicas
    - Rateio origem/destino
    - Retenção biodiesel
    """
    if perc_reducao:
        aliquota_efetiva = aliquota_ad_rem * (1 - perc_reducao / 100.0)
    else:
        aliquota_efetiva = aliquota_ad_rem
    
    valor_proprio = quantidade * aliquota_efetiva
    valor_retencao = (quantidade * aliquota_ad_rem) * (perc_originario / 100.0)
    
    return valor_proprio, valor_retencao
```

## Sistema de Regras e Validações

```python
from python_rule_engine.engine import RuleEngine
from python_rule_engine.models import RuleNode

class MotorTributarioCalculator:
    def __init__(self):
        # Motor de regras para cálculos condicionais complexos
        self.engine = RuleEngine()
        
        # Registro de funções específicas
        self.engine.register_function("calc_cofins", self._calc_cofins)
        self.engine.register_function("calc_cbs", self._calc_cbs)
        # ... outras funções registradas
    
    def calcula_resultado_completo(self, product: dict, contexto: dict) -> dict:
        """
        Executa cálculo completo considerando:
        - CRT (Regime Tributário)
        - Tipo de operação (interna, interestadual)
        - Tipo de pessoa (física, jurídica)
        - Indicadores específicos
        """
        resultado = {}
        
        # Determina qual calculadora usar
        if contexto.get('crt') == 'SimplesNacional':
            resultado.update(self.calcula_csosn(product, contexto.get('csosn')))
        else:
            resultado.update(self.calcula_icms(product, contexto.get('tipo_desconto')))
        
        # Calcula impostos federais
        resultado.update(self.calcula_pis(product, contexto.get('tipo_desconto')))
        resultado.update(self.calcula_cofins(product, contexto.get('tipo_desconto')))
        resultado.update(self.calcula_ipi(product, contexto.get('tipo_desconto')))
        
        # Calcula impostos específicos por contexto
        if contexto.get('operacao') == 'Interestadual':
            resultado.update(self.calcula_difal_fcp(product, contexto.get('tipo_desconto')))
        
        return resultado
```

## Precisão Numérica e Arredondamento

```python
from decimal import Decimal, ROUND_HALF_EVEN

def _round2(v):
    """
    Arredondamento bancário (ROUND_HALF_EVEN) para 2 casas decimais
    Compatível com sistemas contábeis brasileiros
    """
    d = Decimal(str(v))
    return float(d.quantize(Decimal("0.01"), rounding=ROUND_HALF_EVEN))

# Exemplo de uso em todos os cálculos
valor_icms = base * (perc_icms / 100.0)
return {"ValorIcms": _round2(valor_icms)}
```

## Validações e Tratamento de Erros

```python
def valida_calculo_tributario(resultado: dict) -> tuple[bool, list[str]]:
    """
    Valida consistência dos resultados do cálculo tributário
    """
    erros = []
    
    # Valida soma de totais
    if abs(resultado.get('ValorTotal', 0) - 
           sum([resultado.get('ValorIcms', 0),
                resultado.get('ValorPis', 0),
                resultado.get('ValorCofins', 0),
                resultado.get('ValorIpi', 0)])) > 0.01:
        erros.append("Soma de impostos não confere com valor total")
    
    # Valida bases de cálculo não-negativas
    for campo in ['BaseCalculoIcms', 'BaseCalculoPis', 'BaseCalculoCofins']:
        if campo in resultado and resultado[campo] < 0:
            erros.append(f"Base de cálculo {campo} negativa")
    
    return len(erros) == 0, erros
```

## Conclusão

O Motor Tributário SPEDIR representa o estado da arte em cálculo fiscal brasileiro, oferecendo:

1. **Precisão Absoluta**: Implementação fiel das fórmulas oficiais da Receita Federal
2. **Completude**: Suporte a todos os CSTs, CSOSNs, regimes e modalidades
3. **Performance**: Cálculos otimizados para milhares de itens simultâneos
4. **Auditabilidade**: Rastreamento completo de todas as decisões de cálculo
5. **Flexibilidade**: Adaptação a mudanças legislativas sem reengenharia

Através desta arquitetura robusta, o SPEDIR garante que cada cálculo tributário seja não apenas correto, mas também auditável, rastreável e adaptável às constantes mudanças na legislação fiscal brasileira.