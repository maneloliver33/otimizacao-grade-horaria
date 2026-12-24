# Otimização de grade horária

Montagem da grade horária semanal de um curso de Engenharia de Computação por dois caminhos: um modelo de programação linear inteira, que prova a melhor solução, e uma meta-heurística (Evolução Diferencial), que procura uma boa solução sem garantia.

São 58 turmas de disciplina, 158 aulas por semana, 22 professores e 8 salas.

![Grade semanal de uma turma montada pelo modelo](imagens/grade.png)

## Resultado

Z mede os defeitos da grade: janelas de turmas e professores, dias desbalanceados e aulas fora do turno. Quanto menor, melhor.

| Método | Z | Regras violadas | Tempo |
|---|---:|---:|---:|
| **Modelo exato (Pyomo + CBC)** | **4** (ótimo provado) | 0 | 87 s |
| Evolução Diferencial, codificação direta | sem grade válida | 7 | 185 s |
| Evolução Diferencial, decodificador guloso | 264 | 0 | 368 s |
| Evolução Diferencial, guloso com turno do período | 9 | 0 | 421 s |

O modelo exato venceu em qualidade e em tempo. Entre as três versões da meta-heurística, a forma de representar o problema pesou mais que o ajuste dos parâmetros.

Os tempos são de uma mesma máquina e mudam de um computador para outro. As execuções da Evolução Diferencial usam uma única semente, com 1 milhão de avaliações cada.

![Convergência das três codificações](imagens/convergencia.png)

## O que a grade precisa respeitar

- Carga horária exata de cada disciplina, no tipo certo de sala.
- Nenhum conflito de sala, professor ou turma.
- Aulas sempre em blocos de dois horários seguidos, com no máximo um bloco da mesma disciplina por dia.
- A mesma sala para a disciplina durante toda a semana, no modelo exato.

Depois de resolvida, a grade é conferida por um código separado do modelo, que relê aula por aula.

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

O solver CBC já vem com o pacote `pulp` no Windows. Os notebooks estão salvos com os resultados, então dá para ler tudo sem executar.

| Arquivo | Conteúdo |
|---|---|
| [`notebooks/1_modelo_exato.ipynb`](notebooks/1_modelo_exato.ipynb) | Formulação matemática, modelo em Pyomo e validação. Leva alguns minutos. |
| [`notebooks/2_evolucao_diferencial.ipynb`](notebooks/2_evolucao_diferencial.ipynb) | As três codificações, a calibração e a comparação. Leva cerca de meia hora ou mais. |
| [`dados/`](dados) | Disciplinas, horários livres das salas e as duas grades geradas. |

## Sobre os dados

Os nomes dos professores foram trocados por códigos ("Professor 01" a "Professor 22"). A troca não altera o problema: na versão deste repositório, o modelo exato chega ao mesmo Z = 4.

## Origem

Trabalho em grupo da disciplina de Otimização I, na UFCI/MG (antigo CEFET-MG), campus Timóteo, em 2026.
