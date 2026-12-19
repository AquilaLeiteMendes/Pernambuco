---
layout: default
title: "Araripina"
description: "História, memória política, eleições e documentação de Araripina, Pernambuco."
permalink: /Araripina/
---

# Araripina — Pernambuco

Este diretório reúne documentos e conteúdos históricos, políticos e eleitorais sobre o município de **Araripina, no Sertão de Pernambuco**. O material é organizado em páginas Markdown, arquivos de dados eleitorais e publicações de referência.

> **Nota editorial:** este repositório é um projeto de documentação em construção. As informações devem ser conferidas em fontes primárias e oficiais antes de serem utilizadas como referência definitiva. Quando houver divergência entre documentos, ela deve ser registrada e investigada, não corrigida por suposição.

## Conteúdo

### História

A página de história reúne informações sobre a formação administrativa do município, a antiga denominação de São Gonçalo, a emancipação política, a mudança de nome e aspectos da organização territorial.

- [História de Araripina](Hist%C3%B3ria/historia)

### Eleições

A seção eleitoral reúne levantamentos de candidaturas, resultados e representantes eleitos. No momento, há pastas para os pleitos de 1996, 2000, 2004 e 2012.

- [Eleições de 1996 — candidatos](Elei%C3%A7%C3%B5es/Elei%C3%A7%C3%B5es%201996/Candidatos)
- [Eleições de 2000 — candidatos](Elei%C3%A7%C3%B5es/Elei%C3%A7%C3%B5es%202000/Candidatos)
- [Eleições de 2004 — candidatos](Elei%C3%A7%C3%B5es/Elei%C3%A7%C3%B5es%202004/Candidatos)
- [Eleições de 2012 — candidatos eleitos](Elei%C3%A7%C3%B5es/Elei%C3%A7%C3%B5es%202012/Candidatos%20Eleitos)
- [Eleições de 2012 — candidatos por partido](Elei%C3%A7%C3%B5es/Elei%C3%A7%C3%B5es%202012/Candidatos%20por%20Partido)
- [Eleições de 2012 — vereadores](Elei%C3%A7%C3%B5es/Elei%C3%A7%C3%B5es%202012/Vereadores)

**Cobertura incompleta:** os anos acima representam apenas os arquivos atualmente presentes. A ausência de uma pasta não significa ausência de eleição ou de dados para aquele ano.

### Prefeitos

A seção contém listas de gestores nomeados e eleitos, além de páginas biográficas individuais.

- [Lista consolidada de prefeitos](https://github.com/AquilaLeiteMendes/Pernambuco/blob/main/Araripina/Prefeitos.md)
- [Prefeitos nomeados (1928–1947)](Prefeitos/Prefeitos%20nomeados)
- [Prefeitos eleitos (a partir de 1947)](Prefeitos/Prefeitos%20eleitos)
- [Biografia de Evilásio Mateus](Prefeitos/Evil%C3%A1sio%20Mateus%20da%20Silva%20Cardozo)
- [Exemplo de biografia: Valdemir Batista de Souza](Prefeitos/exemplo-Valdemir-Batista-de-Souza)

### Publicações

A pasta contém material bibliográfico relacionado à história política e à representatividade no Araripe.

- [Mulheres do Araripe — Trajetórias de lutas e representatividade política (1982–2004)](Publica%C3%A7%C3%B5es/MULHERES%20DO%20ARARIPE%20%20Trajet%C3%B3rias%20de%20lutas%20e%20representatividade%20pol%C3%ADtica%20%20(1982-2004).pdf)

## Organização de arquivos

```text
Araripina/
├── README.md
├── História/
│   └── historia.md
├── Eleições/
│   ├── Eleições 1996/
│   ├── Eleições 2000/
│   ├── Eleições 2004/
│   └── Eleições 2012/
├── Prefeitos/
│   ├── Prefeitos eleitos.md
│   ├── Prefeitos nomeados.md
│   └── páginas biográficas
├── Publicações/
│   └── documentos em PDF
├── Prefeitos.md
└── Vereadores.md
```

## Padrão recomendado para novas contribuições

1. **Identifique a fonte:** informe órgão, documento, URL, página e data de acesso sempre que possível.
2. **Preserve a transcrição original:** não altere grafias, nomes, siglas partidárias ou números de votos sem registrar a justificativa.
3. **Separe dado e interpretação:** tabelas de resultados devem ser distintas de textos analíticos ou biográficos.
4. **Registre períodos com precisão:** diferencie mandato, exercício interino, afastamento, substituição e nomeação.
5. **Indique incertezas:** use observações como “não localizado”, “não informado” ou “em verificação” em vez de preencher lacunas por inferência.
6. **Padronize arquivos:** prefira nomes descritivos, extensão `.md` para Markdown e acentuação consistente.
7. **Atualize esta página:** ao adicionar um novo ano eleitoral, biografia ou publicação, inclua o link correspondente nesta lista.

## Pontos de atenção editorial

- As listas de prefeitos em arquivos diferentes devem ser comparadas antes de qualquer consolidação, especialmente quanto a datas, partidos, nomes e vice-prefeitos.
- Os registros eleitorais devem manter a distinção entre candidato, eleito, suplente e situação de candidatura.
- Datas e narrativas históricas precisam de referências verificáveis. Se duas fontes apresentarem datas diferentes para um mesmo evento, documente a divergência.
- Biografias devem identificar a origem de informações sobre formação, cargos, votação e realizações administrativas.

## Tecnologia

O repositório utiliza **Jekyll** para gerar um site estático a partir de arquivos Markdown, layouts HTML, includes Liquid e folhas de estilo CSS. As páginas desta seção herdam o layout padrão do site e podem utilizar componentes reutilizáveis, como o cartão biográfico.

Para visualizar o site localmente, consulte a documentação oficial do Jekyll: https://jekyllrb.com/docs/.

## Fontes e responsabilidade

As referências citadas nas páginas individuais devem ser priorizadas e, sempre que possível, complementadas por fontes primárias, como:

- Tribunal Superior Eleitoral (TSE) e Tribunal Regional Eleitoral de Pernambuco (TRE-PE);
- legislação estadual e municipal;
- IBGE;
- Câmara Municipal e Prefeitura de Araripina;
- arquivos públicos, jornais da época, livros e estudos acadêmicos.

Este projeto tem finalidade documental e informativa. A inclusão de um dado não representa, por si só, certificação de sua exatidão histórica.
