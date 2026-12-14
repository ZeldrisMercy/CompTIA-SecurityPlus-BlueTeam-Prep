<img src="assets/banners/guide.svg" width="100%" alt="Section banner">

# Como estudar Security+ com uma IA

[🏠 Home](README.md) · [📚 Modules](Modules/README.md) · [⏱️ Mock A](Practice/Mock-A.md) · [⏱️ Mock B](Practice/Mock-B.md)

Use uma conversa por domínio ou por simulado. Anexe o guia do domínio, os objetivos oficiais e o caderno de perguntas. Guarde a chave de respostas para a correção. Os exercícios e as respostas técnicas abaixo usam inglês, como na preparação para o SY0-701.

## 1. Comece pelo que consegue explicar

Escolha um objetivo, leia o verbo do edital e escreva à mão o que ele pede. Para 3.4, por exemplo, desenhe de memória uma restauração com dois serviços em paralelo. Marque onde começa o relógio do RTO e de onde vem o ponto de recuperação. Só então compare com o guia.

> **Prompt para diagnóstico.** “Use objective 3.4 in the attached SY0-701 blueprint. Ask me for one explanation, one calculation and one counterexample about recovery. Wait for my answers. Then map each correction to the objective and identify any assumption you made.”

## 2. Use a IA como aplicadora

Abra um dos simulados e responda em blocos de cinco. Registre a confiança como L, M ou H. Guarde uma cópia das respostas antes de enviar o próximo bloco. Isso permite retomar depois de uma interrupção.

> **Prompt para aplicação.** “Administer the attached Mock A exactly as written, in blocks of five. Keep the original IDs and options. After each block, return a receipt listing my selections and confidence, with no hints or grading. Then present labs A1 and A2 with all exhibits. Wait for my final submission.”

Exemplo de recibo: `A01 D/H · A02 A/M · A03 B/L · A04 C/H · A05 A+D/M`. As letras ilustram o formato de registro.

## 3. Corrija com uma chave e uma rubrica

Depois da entrega, anexe o gabarito correspondente e as soluções práticas. Peça para confrontar a sua resposta com o campo exato da rubrica. Em múltipla seleção, o conjunto precisa coincidir por inteiro. Nas PBQs, cada campo recebe crédito independente. Calcule MCQ e prática em linhas distintas.

> **Prompt para correção.** “Grade against the attached keys. Return item ID, my answer, expected answer, confidence, points and the decisive clue. Show MCQs as correct/20 and practical fields as correct/12. For a calculation show the start time, dependencies and units. Flag ambiguous wording or a conflict with the supplied key for manual review.”

Se a correção oferecer duas notas para o mesmo item, volte à resposta registrada. Confira os cálculos à mão e exija a passagem exata das notas ou do edital para resolver uma divergência de escopo. O edital define o assunto. Para detalhes de implementação, consulte a documentação primária da tecnologia.

## 4. Transforme um erro recorrente em uma nova decisão

| Registro no caderno | Exemplo preenchido |
|---|---|
| Minha hipótese | A conexão HTTPS autenticou a origem do pacote de software. |
| Pista que decide | O exercício pede a identidade do **publicador** do artefato. |
| Evidência a procurar | Assinatura, chave de release autorizada, manifesto de versão e situação do certificado. |
| Variação para o reteste | O hash confere com o manifesto, mas o pacote veio de uma pipeline não autorizada. Qual gate falhou? |

> **Prompt para reteste.** “Generate one new synthetic case about my missed distinction. Change the asset, the decisive constraint and the ordering of the options. Withhold the solution. After I answer, explain why the strongest alternative loses.”

Para comparar tentativas, registre a data real, a dificuldade, o tempo e quais itens eram inéditos. Refaça primeiro erros de alta confiança e acertos por chute. Use telemetria fictícia ao pedir variações de um caso do trabalho.

[Simulado A](Practice/Mock-A.md) · [Simulado B](Practice/Mock-B.md) · [Método em inglês](Study-Method.md)

---

<div align="center">

[🏠 Home](README.md) · [📚 Modules](Modules/README.md) · [⏱️ Mock A](Practice/Mock-A.md) · [⏱️ Mock B](Practice/Mock-B.md)


</div>
