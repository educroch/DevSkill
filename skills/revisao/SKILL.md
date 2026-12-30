---
name: revisao
description: Revisa alterações locais de código com perspectivas Sonar e Tech Lead, consolida findings priorizados e recomenda correções. Use para revisar um diff antes do commit ou quando pedirem code review.
license: MIT
---

# Revisão

Revise o working tree completo, sem editar arquivos. Faça duas passagens distintas — Sonar e Tech Lead — e depois consolide os findings. Execute as passagens em sequência; não dependa de subagentes, comandos ou permissões específicos de um vendor.

## Escopo da revisão

- Inclua alterações staged, unstaged e arquivos untracked.
- Colete o escopo com `git diff --no-color`, `git diff --cached --no-color` e `git ls-files --others --exclude-standard`.
- Monte a lista única de arquivos alterados com `git diff --name-only`, `git diff --cached --name-only` e `git ls-files --others --exclude-standard`.
- Leia o conteúdo completo de cada arquivo alterado, inclusive untracked; use os diffs como apoio, não como substituto da leitura.
- Revise somente arquivos alterados e o contexto vizinho necessário.
- Se uma saída estiver truncada, leia o arquivo pelo caminho. Não trate uma falha ao inspecionar como ausência de findings.

## Passagem Sonar

Aplique somente as regras listadas abaixo. Evite nits de estilo ou findings sem risco concreto.

### C#

- Até 3% de duplicação de código.
- Métodos e propriedades que não acessam dados de instância devem ser `static` (S2325).
- Simplifique loops com expressões LINQ quando apropriado (S3267).
- Métodos não devem ter parâmetros em excesso; limite de 7 (S107).
- Evite literais de string duplicados (S1192).
- Expressões regulares devem especificar timeout (S6444).
- Formatação de consultas SQL é sensível à segurança (S2077).
- Construtores devem chamar somente métodos não sobrescrevíveis (S1699).
- Não faça casts duplicados (S3247).
- Templates de logging devem ser constantes (S2629).
- Remova atribuições não utilizadas (S1854).
- Evite operadores ternários aninhados (S3358).
- Marque atributos customizados com `System.AttributeUsageAttribute` (S3993).

### TypeScript

- Campos atribuídos somente no construtor devem ser `readonly` (S2933).
- Desabilitar a sanitização integrada do Angular é sensível à segurança (S6268).

## Passagem Tech Lead

Avalie os arquivos alterados e o contexto necessário quanto a:

- Aderência a SOLID, quando relevante.
- Segurança e código defensivo: validação de entradas, limites de autorização e manipulação de dados sensíveis.
- Coesão, acoplamento, responsabilidades de módulos e desvios de arquitetura.
- Consistência com padrões e convenções existentes.
- Impacto na testabilidade e riscos operacionais ocultos.

Evite teoria genérica. Cada finding deve apontar um problema concreto em uma localização alterada ou no contexto diretamente relacionado.

## Consolidação e saída

- Combine as duas passagens, remova duplicatas e ordene findings por severidade (alta, média, baixa).
- Atribua cada finding à origem `sonar-review`, `tech-lead-review` ou `Ambos`.
- Retorne somente o relatório, sem texto motivacional:

```text
Decisão: aprovar | precisa-mudar
Resumo: <um parágrafo curto>
Findings:
- número
  severidade: alta | média | baixa
  origem: sonar-review | tech-lead-review | Ambos
  localização: caminho e linha ou bloco mais próximo
  problema: uma frase
  risco/impacto: uma frase
  ação-recomendada: correção concreta
Pequenos ganhos: <até cinco correções de pequeno esforço>
```

Se não houver problemas, retorne `Decisão: aprovar` e `Nada encontrado`.

## Restrições

- Não edite arquivos.
- Não rode builds ou testes, a menos que a pessoa usuária peça explicitamente.
- Seja rigoroso e objetivo; não reporte problemas sem evidência no diff e contexto lido.
