# Fluxo: Contas a Pagar e Contas a Receber

Abaixo estão duas versões do fluxo em Mermaid: a sua versão original e uma versão melhorada com subgrupos (swimlanes) para separar claramente os fluxos de Contas a Pagar e Contas a Receber.

```mermaid
%% Versão original (mantida para referência)
flowchart TD

    A[Início] --> B[Recebimento de documentos<br>Notas fiscais, boletos, contratos]
    B --> C[Classificação do documento]

    C --> D{É Contas a Pagar?}

    %% --- Fluxo Contas a Pagar ---
    D -->|Sim| P1[Registro da despesa no sistema<br>Centro de custo, vencimento]
    P1 --> P2[Verificação e validação<br>Conferência de dados]
    P2 --> P3[Aprovação do pagamento<br>Gerente/Diretor]
    P3 --> P4[Agendamento do pagamento]
    P4 --> P5[Execução do pagamento]
    P5 --> P6[Baixa automática ou manual]
    P6 --> P7[Arquivo do comprovante]
    P7 --> F1[Fim do Fluxo - Contas a Pagar]

    %% --- Fluxo Contas a Receber ---
    D -->|Não| R1[Registro da receita no sistema<br>Cliente, valor, NF, vencimento]
    R1 --> R2[Envio da cobrança ao cliente]
    R2 --> R3[Acompanhamento da cobrança]

    R3 --> R4{Cliente pagou?}

    R4 -->|Sim| R5[Baixa da receita]
    R5 --> R6[Arquivo do comprovante]
    R6 --> F2[Fim do Fluxo - Contas a Receber]

    R4 -->|Não| R7[Envio de lembrete<br>Negociação]
    R7 --> R3
```

```mermaid
%% Versão melhorada com subgrupos (swimlanes)
flowchart TD
    A[Início] --> B[Recebimento de documentos<br>Notas fiscais, boletos, contratos]
    B --> C[Classificação do documento]
    C --> D{É Contas a Pagar?}

    subgraph PAY [Contas a Pagar]
      direction TB
      D -->|Sim| P1[Registro da despesa no sistema<br>Centro de custo, vencimento]
      P1 --> P2[Verificação e validação<br>Conferência de dados]
      P2 --> P3[Aprovação do pagamento<br>Gerente/Diretor]
      P3 --> P4[Agendamento do pagamento]
      P4 --> P5[Execução do pagamento]
      P5 --> P6[Baixa automática ou manual]
      P6 --> P7[Arquivo do comprovante]
      P7 --> F1[Fim do Fluxo - Contas a Pagar]
    end

    subgraph REC [Contas a Receber]
      direction TB
      D -->|Não| R1[Registro da receita no sistema<br>Cliente, valor, NF, vencimento]
      R1 --> R2[Envio da cobrança ao cliente]
      R2 --> R3[Acompanhamento da cobrança]
      R3 --> R4{Cliente pagou?}
      R4 -->|Sim| R5[Baixa da receita]
      R5 --> R6[Arquivo do comprovante]
      R6 --> F2[Fim do Fluxo - Contas a Receber]
      R4 -->|Não| R7[Envio de lembrete<br>Negociação]
      R7 --> R3
    end
```

Instruções rápidas:
- Para visualizar: cole o conteúdo num arquivo Markdown (.md) em um repositório GitHub (GitHub renderiza blocos mermaid) ou use o Mermaid Live Editor (https://mermaid.live).
- Para exportar PNG/SVG localmente: instale o mermaid-cli (npm i -g @mermaid-js/mermaid-cli) e execute:
  - mmdc -i fluxo-contas.md -o fluxo-contas.png
- Se quiser que eu gere o PNG/SVG e faça commit no seu repositório, me informe o repositório alvo no formato owner/repo e a branch.

Checklist de melhorias possíveis (posso aplicar automaticamente):
- Adicionar responsáveis por etapas (roles) e prazos.
- Integrar com sistema financeiro: apontar APIs/fields necessários (centro de custo, CFOP, conta contábil).
- Transformar em BPMN (arquivo .bpmn) para importação em ferramentas de workflow.
- Criar documentação passo-a-passo para a equipe com templates de e-mail de cobrança e checklist de aprovação.
