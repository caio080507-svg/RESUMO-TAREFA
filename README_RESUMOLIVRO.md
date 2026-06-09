# Resumo – Código Limpo (Clean Code)

**Autor:** Robert C. Martin

## Capítulo 2 – Nomes Significativos

O autor destaca que a escolha de bons nomes é uma das tarefas mais importantes da programação. Variáveis, funções, classes e arquivos devem possuir nomes claros e descritivos, permitindo que qualquer desenvolvedor compreenda rapidamente sua finalidade.

### Principais ensinamentos

- Utilizar nomes que revelem claramente a intenção do código.
- Evitar abreviações desnecessárias e nomes genéricos.
- Criar nomes fáceis de pronunciar e pesquisar.
- Evitar informações enganosas ou ambíguas.
- Manter um padrão de nomenclatura consistente em todo o projeto.
- Adicionar contexto quando necessário, mas sem exageros.

### Exemplo

❌ Ruim:

```java
int d;
```

✅ Melhor:

```java
int diasDesdeUltimoPagamento;
```

A principal ideia do capítulo é que nomes bem escolhidos reduzem a necessidade de comentários e tornam o código mais compreensível.

---

## Capítulo 4 – Comentários

Segundo o autor, comentários não devem ser utilizados para compensar um código mal escrito. O ideal é que o próprio código seja suficientemente claro para explicar seu funcionamento.

### Comentários úteis

- Explicações de regras complexas de negócio.
- Avisos importantes sobre consequências de determinadas ações.
- Documentações legais ou obrigatórias.
- Marcação de tarefas futuras (TODOs).

### Comentários prejudiciais

- Comentários redundantes.
- Comentários desatualizados.
- Explicações óbvias.
- Trechos de código comentados e abandonados.
- Comentários confusos ou vagos.

### Exemplo

❌ Ruim:

```java
// Soma 1 ao contador
contador++;
```

✅ Melhor:

```java
contador++;
```

O capítulo reforça que comentários devem ser usados apenas quando realmente agregam valor ao entendimento do código.

---

## Capítulo 5 – Formatação

A formatação influencia diretamente a legibilidade e a manutenção do software. Um código bem organizado transmite profissionalismo e facilita o trabalho em equipe.

### Principais recomendações

- Manter arquivos e funções organizados.
- Agrupar informações relacionadas próximas umas das outras.
- Utilizar espaçamentos consistentes.
- Seguir padrões de formatação definidos pela equipe.
- Organizar o código de forma que os conceitos mais importantes apareçam primeiro e os detalhes depois.

### Exemplo

❌ Difícil de ler:

```java
if(usuario!=null){if(usuario.isAtivo()){enviarEmail();}}
```

✅ Melhor:

```java
if (usuario != null) {
    if (usuario.isAtivo()) {
        enviarEmail();
    }
}
```

A formatação adequada torna o código mais fácil de compreender e reduz erros durante futuras modificações.

---

## Conclusão

Os capítulos 2, 4 e 5 demonstram que a qualidade do código não depende apenas de funcionar corretamente. Um software bem desenvolvido deve ser fácil de entender, modificar e manter. Para isso, é fundamental utilizar nomes significativos, evitar comentários desnecessários e seguir padrões consistentes de formatação. Essas práticas aumentam a produtividade da equipe e reduzem os custos de manutenção ao longo do tempo.

## Referência

Martin, Robert C. *Código Limpo: Habilidades Práticas do Agile Software*.
