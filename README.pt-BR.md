# CompTIA Security+ · Blue Team Notebook

[Read in English](README.md) · Versão em português

<picture>
  <source media="(max-width: 600px)" srcset="assets/egress-mobile.png">
  <img src="assets/egress.png" alt="Caso de treino DEV-21. Das 09:00 às 09:08 UTC, VPN, endpoint, firewall, DLP e proxy registram cinco eventos em sequência.">
</picture>

Às 09:02, alguém abre um compactador na estação DEV-21. Dois minutos depois, o firewall registra uma conexão HTTPS de saída. Antes de escrever *“houve exfiltração”* no relatório, **qual registro ligaria o processo ao envio de um arquivo?** Esse é o ponto de partida do [PBQ de investigação](Practice/PBQ-Workbook.md#case-5).

Estudei e fiz a prova em inglês. Passei no SY0-701 em 12 de dezembro de 2026. Reuni aqui os 28 módulos, um por objetivo, cada um com resumo, modelo mental em Mermaid, notas completas, armadilhas da prova, caso de SOC, 12 questões, uma PBQ e gabarito comentado, além dos exercícios que uso para revisitar as decisões da prova com olhar de SOC.

## Trilha por domínio

| Domínio | Peso na prova | Objetivos |
|---|---:|---|
| [01 - General Security Concepts](Modules/01%20-%20General%20Security%20Concepts/README.md) | 12% | 1.1–1.4 |
| [02 - Threats, Vulnerabilities and Mitigations](Modules/02%20-%20Threats%2C%20Vulnerabilities%20and%20Mitigations/README.md) | 22% | 2.1–2.5 |
| [03 - Security Architecture](Modules/03%20-%20Security%20Architecture/README.md) | 18% | 3.1–3.4 |
| [04 - Security Operations](Modules/04%20-%20Security%20Operations/README.md) | 28% | 4.1–4.9 |
| [05 - Security Program Management and Oversight](Modules/05%20-%20Security%20Program%20Management%20and%20Oversight/README.md) | 20% | 5.1–5.6 |

[Buscar um conceito ou submódulo](Concept-Index.md) · [Abrir a pasta de módulos](Modules/)

**Cadernos integrais em PDF:** [Domínio 1](PDF/Domain-1-Notebook.pdf) · [Domínio 2](PDF/Domain-2-Notebook.pdf) · [Domínio 3](PDF/Domain-3-Notebook.pdf) · [Domínio 4](PDF/Domain-4-Notebook.pdf) · [Domínio 5](PDF/Domain-5-Notebook.pdf)

## Aulas recuperadas do chat de estudos

Estas seções recuperam as aulas de setembro a novembro, incluindo o Notebook Summary manuscrito, os modelos mentais, as comparações e as aplicações em infraestrutura. O suplemento de criptografia registra a revisão feita depois da primeira aula. Para a cobertura do edital inteiro, use os cinco guias de domínio abaixo.

- [1.1 · Security Controls](Study-Notebook/1.1.md)
- [1.2 · Fundamental Security Concepts](Study-Notebook/1.2.md)
- [1.3 · Change Management](Study-Notebook/1.3.md)
- [1.4 · Cryptography and PKI](Study-Notebook/1.4.md)
- [1.4-supplement · Cryptography Notebook Supplement](Study-Notebook/1.4-supplement.md)
- [2.1 · Threat Actors and Motivations](Study-Notebook/2.1.md)

## Três casos para abrir o caderno

| Caso | Decisão que o exercício pede |
|---|---|
| [Atualização de software](Practice/PBQ-Workbook.md#case-3) | O HTTPS é válido, o hash diverge e há um aviso sobre o certificado de assinatura. Que evidência permite liberar o pacote? |
| [Recuperação após ransomware](Practice/PBQ-Workbook.md#case-6) | Escolher uma cadeia limpa de backups e calcular quanto dado se perde e a que horas o serviço volta. |
| [Acesso corporativo com EAP-TLS](Practice/PBQ-Workbook.md#case-7) | Decidir quais dispositivos entram na rede, quais vão para remediação e o que fazer com uma sessão já aberta. |

## Do alerta à evidência

No caso da DEV-21, três fontes respondem a perguntas diferentes. A coincidência de horários justifica investigar. Para concluir o que saiu da estação, ainda é preciso ligar processo, conexão e arquivo.

```mermaid
flowchart TD
    A["Conexão HTTPS às 09:04"] --> E["Endpoint: qual processo abriu o socket?"]
    A --> P["Proxy: houve upload e para qual destino?"]
    E --> C["Correlacionar host, sessão e horário"]
    P --> C
    C --> F["Aplicação de destino: existe recibo do arquivo?"]
```

## Guias por domínio

| Guia em inglês | Pergunta de referência | Peso |
|---|---|---:|
| [01 · General Security Concepts](SecurityPlus-Master-Guide/Domain-1.md) | Quem decide o acesso e quem consegue encerrá-lo? | 12% |
| [02 · Threats, Vulnerabilities and Mitigations](SecurityPlus-Master-Guide/Domain-2.md) | Até onde os indícios sustentam uma hipótese sobre o atacante? | 22% |
| [03 · Security Architecture](SecurityPlus-Master-Guide/Domain-3.md) | Se o banco e a aplicação voltam em paralelo, qual caminho determina o tempo de recuperação? | 18% |
| [04 · Security Operations](SecurityPlus-Master-Guide/Domain-4.md) | Que fonte de telemetria responde à pergunta do incidente? | 28% |
| [05 · Security Program Management and Oversight](SecurityPlus-Master-Guide/Domain-5.md) | Quem aceita o risco residual e qual evidência fica registrada? | 20% |

## Como eu revisava

Eu escrevia o **Notebook Summary** à mão, respondia em inglês e marcava minha confiança antes de abrir o gabarito. Num exercício de mudança, a palavra decisiva era **VPN**. Restringir a origem numa regra de RDP ainda deixaria aberto um caminho que o chamado não autorizava. Anotar a restrição do cenário me ajudava a revisar o motivo da resposta. [Método de estudo](Study-Method.md) · [Caso de acesso remoto](Practice/PBQ-Workbook.md#case-2)

## Simulados, IA e PDFs

| Material | Como usar |
|---|---|
| [Simulado A](Practice/Mock-A.md) · [Simulado B](Practice/Mock-B.md) | Cada prova tem 20 questões e duas PBQs com seis decisões cada. Reserve 45 minutos por prova e anote sua confiança. |
| [Caderno de oito PBQs](Practice/PBQ-Workbook.md) | Treine uma habilidade por vez, de análise de tráfego a recuperação de backups. |
| [Como estudar com uma IA](Study-with-AI.md) | Quatro prompts para aplicar a prova, registrar respostas, corrigir com a rubrica e retestar erros. |
| [Quick Review](SecurityPlus-Master-Guide/Quick-Review.md) | Consulte distinções técnicas que aparecem nos casos. |

**Para baixar ou imprimir:** [Guia dos 28 objetivos e método com IA](PDF/SecurityPlus-Field-Guide.pdf) · [Caderno de provas e PBQs](PDF/SecurityPlus-Practice.pdf) · [Gabaritos comentados](PDF/SecurityPlus-Answer-Key.pdf).

Do meu compêndio de novembro, incluí as páginas originais sobre a montagem de uma aula e o exemplo completo de formato do módulo 2.1. [Baixar seleção do compêndio (11 páginas)](PDF/Studies-Compendium-Selections.pdf).

[PDF oficial dos objetivos SY0-701](https://lecbyo.files.cmp.optimizely.com/download/cf25ec24b8a511ef9ecbb69c0f9687be) · [Caderno anterior da ISC2 CC](https://github.com/ZeldrisMercy/ISC2-CC-BlueTeam-Prep)
